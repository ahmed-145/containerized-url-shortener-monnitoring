# Containerized URL shortener

Create short links and track redirects with a Node.js API backed by SQLite.\
Prometheus collects request metrics and Grafana shows traffic, latency and errors.

## Run locally

From the repository root, start the [Docker Compose stack](docker-compose.yml) with Docker Compose v2.

```sh
docker compose up -d --build
docker compose ps
```

Open the [shortener](http://localhost:8080/) and create a link. Follow it, then check [Grafana](http://localhost:3001/) or [Prometheus](http://localhost:9090/) to see the traffic. Set `CEREBRAS_API_KEY` for AI reports.

Run `docker compose down` to stop the stack and keep its data volumes.

## Architecture

Nginx serves the frontend on container port 80, published on host port 8080. Express handles links and exposes metrics through `prom-client`. GitHub Actions runs the build, API checks and security scans.

```
┌─────────────────┐
│   Client/User   │
│    (Browser)    │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────┐
│  Frontend (Nginx + Dashboard)   │
│  Port: 80                       │
│  - URL Shortener UI             │
│  - Real-time Metrics Dashboard  │
│  - Embedded Grafana Dashboards  │
└─────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────┐
│  URL Shortener Backend          │
│  (Node.js + Express)            │
│  Port: 3000                     │
│  - POST /api/shorten            │
│  - GET /:code                   │
│  - GET /metrics                 │
└─────┬───────────────────┬───────┘
      │                   │
      ▼                   ▼
┌─────────────┐    ┌──────────────┐
│   SQLite    │    │  Prometheus  │
│  Database   │    │  Port: 9090  │
│  (Volume)   │    │  - 30d data  │
└─────────────┘    └──────┬───────┘
                          │
                          ▼
                   ┌──────────────────┐
                   │    Grafana       │
                   │   Port: 3001     │
                   │                  │
                   │ Dashboards (3):  │
                   │ • Main (5)       │
                   │ • Analytics (7)  │
                   │ • Health (7)     │
                   │                  │
                   │ 🚨 Alerts (2)    │
                   └──────────────────┘
```

## Load test

**1,752 req/s and 68 ms P95 at 100 concurrent users** on 29 November 2026.

**Test Configuration:**
- Tool: Apache Bench (ab)
- Date: 29 November 2026 (re-measured on my laptop: Ryzen 5 7235HS, 11 GB RAM, Pop!_OS 24.04, Docker)
- Endpoint: POST /api/shorten
- Requests: 1,000 / 5,000 / 10,000 at 10 / 50 / 100 concurrent users

**Results (after the SQLite WAL, cache-aside and click batching changes):**

| Metric | Light Load (10) | Moderate (50) | Heavy (100) |
|--------|----------------|---------------|------------|
| **Requests/sec** | 1128.4 | 1605.7 | 1752.3 |
| **Mean Latency** | 8.9ms | 31.1ms | 57.1ms |
| **P95 Latency** | 13ms | 41ms | 68ms |
| **Failed Requests** | 0 real* | 0 real* | 0 real* |

*Apache Bench counted some responses as "failed" only because the response body length varies (it contains the numeric ID). There were zero connection errors, non-2xx responses or timeouts in any run.

Before those changes, the same test on the same laptop managed 36 req/sec at 10 users and 86 req/sec at 100 users (P95 4.8s).

**Conclusion:** ✅ Handles 100 concurrent users at 1,752 req/sec with 68ms P95. The >2000 req/sec stretch target (NFR-3) was not reached.

To reproduce the [week-four test](docs/completed/week4.md) with Apache Bench, start the stack and run these commands from the repository root. The [sample payload](docs/evidence/post_data.json) uses the URL from the [quick test](scripts/load_test_quick.sh). The original run script was not retained.

```sh
cd docs/evidence
ab -n 1000 -c 10 -p post_data.json -T application/json http://localhost:3000/api/shorten
ab -n 5000 -c 50 -p post_data.json -T application/json http://localhost:3000/api/shorten
ab -n 10000 -c 100 -p post_data.json -T application/json http://localhost:3000/api/shorten
```

## What I would do next

- Update the backend base image and check the remaining Trivy findings.
- Test the next major version of `tar` against the SQLite build.
- Save raw Apache Bench output alongside each future benchmark.

## Project records

The [build log](docs/BUILD_LOG.md) includes the sprint history, requirements, design diagrams and roadmap for phases 5–11.

[DevOps Engineer brief](docs/deliverables/DevOps%20Engineer.pdf) · [Project documentation](docs/deliverables/Project%20Documentation.pdf) · [Sample monitoring report](docs/evidence/report_2026-01-27T03-57-44-536Z.pdf)
