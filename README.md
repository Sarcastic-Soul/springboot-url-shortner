# TrimURL

A URL shortener built to keep serving redirects under heavy load: Spring Boot, Valkey, PostgreSQL and Kubernetes.

[Demo video](#demo) · [Architecture](ARCHITECTURE.md) · [Load test results](load_tests/PERFORMANCE_RESULTS.md) · [Environments](ENVIRONMENTS.md)

[![CI Gate](https://github.com/Sarcastic-Soul/springboot-url-shortner/actions/workflows/k6-gate.yml/badge.svg)](https://github.com/Sarcastic-Soul/springboot-url-shortner/actions/workflows/k6-gate.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

![TrimURL, a URL shortener, with its web app and the path a redirect takes through the caches](docs/cover.png)

## Demo

https://github.com/user-attachments/assets/aac96858-d834-4734-870e-3b60ef66e5f8

## Why it is interesting

- **No database write on a redirect.** The path is Caffeine, then Valkey, then PostgreSQL, and the click goes to a Valkey stream that a consumer group writes in batches.
- **Overload fails fast.** Database paths sit behind a bulkhead sized from the connection pool, so a flood gets a quick `503` instead of a hung thread.
- **Built to run on Kubernetes.** Helm chart with three environments, an HPA that scales the backend from 3 to 15 pods in production, and Prometheus, Grafana and Loki.
- **Load tested in CI with k6.** A short gate runs on every pull request. In the last load run it served about 2,180 requests per second with no redirect errors ([details and caveats](#benchmarks)).

## What it does

- **Short links** with TSID codes, optional expiry and custom aliases
- **Protection:** password-locked links, click limits, blocking of unsafe URL schemes and listed domains
- **Analytics:** device, browser, OS and referer per click
- **Accounts:** JWT login, paginated dashboard, edit, delete and bulk delete
- **Anonymous use:** plain links only, expiry required and capped at 7 days
- **Rate limits** per identity: 20 per minute anonymous, 200 per minute signed in

## Architecture

```mermaid
flowchart TD
    Client["Client"] --> Ingress["Nginx Ingress"]

    subgraph K8s["Kubernetes"]
        Ingress -->|"/"| Frontend["React SPA on nginx"]
        Ingress -->|"/api, /{shortCode}"| Backend["Spring Boot<br/>HPA 3–15"]

        Backend -->|"hit"| Caffeine["Caffeine<br/>in-process, 50k"]
        Backend -->|"miss"| Valkey[("Valkey<br/>cache · rate limit · click stream")]
        Backend -->|"miss, bulkheaded"| Postgres[("PostgreSQL 17")]

        Backend -->|"async enqueue"| Valkey
        Valkey -->|"consumer group, batched"| Backend
        Backend -->|"batch insert + counter"| Postgres

        Cron["CronJobs<br/>cleanup · retention"] --> Postgres
        Migrate["pre-upgrade Job<br/>Flyway"] --> Postgres

        Backend -.->|"/actuator/prometheus"| Prom["Prometheus → Grafana → Loki"]
    end
```

[ARCHITECTURE.md](./ARCHITECTURE.md) covers caching, scaling and load testing.

## Quick start

You need Docker, Java 21 and Node.js.

```bash
git clone https://github.com/Sarcastic-Soul/springboot-url-shortner.git
cd springboot-url-shortner
(cd frontend && npm install)

make dev-up          # Postgres on :5432, Valkey on :6379
make dev-backend     # API on :8080
make dev-frontend    # web app on :3000 (second terminal)
```

API docs are at `http://localhost:8080/swagger-ui/index.html`.

To deploy to the Kubernetes cluster your `kubectl` points at:

```bash
export POSTGRES_PASSWORD="$(openssl rand -base64 32)"
export JWT_SECRET="$(openssl rand -base64 48)"
make prod-deploy
make obs-deploy      # optional: Prometheus, Grafana and Loki
```

Secrets have no defaults: a missing one fails the install. See [ENVIRONMENTS.md](./ENVIRONMENTS.md) for dev, prod and test setup.

## Benchmarks

Last capacity run: 19 August 2026, commit `bf2abd8`. One GitHub Actions runner hosted the cluster, PostgreSQL, Valkey, every backend pod and k6 itself, so these are **regression numbers, not capacity numbers**.

| k6 suite | Requests | Throughput | Redirect p95 | Create p95 | Redirect errors |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Load (up to 2,000 virtual users) | 828,717 | 2,180 req/s | 647 ms | 4.6 s | 0.00% |
| Spike (up to 4,000 virtual users) | 198,732 | 666 req/s | 30 s | 30 s | 7.81% |
| Soak (up to 1,000 virtual users) | 636,252 | 1,458 req/s | 185 ms | 284 ms | 0.00% |

The spike test overruns this single runner. The test data also fits in the in-process cache, so these runs do not measure Valkey or PostgreSQL on the read path. [load_tests/BASELINE.md](load_tests/BASELINE.md) explains how to record numbers on real hardware.

## Screenshots

| Web app | API (Swagger) | Grafana |
| :---: | :---: | :---: |
| ![TrimURL web app creating a short link](./assets/app.png) | ![Swagger API page](./assets/swagger.png) | ![Grafana dashboard](./assets/graphana.png) |

## Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Java 21, Spring Boot 4.1, Spring Security, Spring Data JPA, Flyway, Resilience4j |
| **Data** | PostgreSQL 17, Valkey 8 (cache · rate limit · streams), Caffeine |
| **Frontend** | React 19, TypeScript, Vite, React Query |
| **Infrastructure** | Docker, Kubernetes, Helm (3 environments), HPA, PDB, CronJobs |
| **Observability** | Micrometer/Prometheus, Grafana, Loki |
| **Testing** | JUnit 5, Mockito, k6 |

## Layout

```
backend/               Spring Boot application and Flyway migrations
frontend/              React + Vite SPA, built into an nginx image
chart/                 Helm chart: values-dev / values-loadtest / values-prod
chart/observability/   Prometheus, Grafana, Loki, dashboards
load_tests/            k6 suites: gate, load, spike, soak, resilience
dev/                   docker-compose for local dependencies
.github/workflows/     chart lint, Tier A gate, Tier B capacity, Tier C resilience
```

## License

[MIT](./LICENSE)
