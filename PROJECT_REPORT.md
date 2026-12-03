# Project 23 Containerized URL Shortener Platform

## Project overview

Project 23 turns long HTTP and HTTPS URLs into short links. A React interface lets users create and copy links, FastAPI validates requests and handles redirects, and PostgreSQL stores link mappings. The project runs locally with Docker Compose and deploys to Kubernetes with Ansible. Every API replica shares the same database, so any ready replica can resolve a stored link.

The current `main` commit, `c7148b0`, passed CI on 3 December 2026. Earlier minikube tests demonstrated persistence, autoscaling and a rolling update under load. The post-fix ramp sustained roughly 200 requests per second with zero failed requests. The tests did not establish the PRD’s 200 ms p95 redirect target at that load. [GitHub Actions run](https://github.com/Sumukha-Rao/DevOps-PBL/actions/runs/47038963595) · [Stress test results](STRESS_TEST_RESULTS.md#7-after-fixes)

## Application architecture

**Figure 1. Request path on Kubernetes**

> Browser → Ingress → API Service → FastAPI pods → PostgreSQL
>
> PostgreSQL → 1 GiB persistent volume claim

| Component | Responsibility |
| --- | --- |
| React and Vite | Build and display the web interface. Users can create a short link and copy it, including through the HTTP Ingress. |
| FastAPI and Uvicorn | Serve the frontend bundle and REST API on the same origin, validate URLs and issue redirects. |
| PostgreSQL 17 | Store each short code and destination in the `links` table. The code is the primary key. |

The API accepts only HTTP and HTTPS destinations and rejects embedded credentials. It generates an eight-character alphanumeric code with Python’s `secrets` module and makes up to five attempts to allocate a unique code. The returned short URL uses the request origin. [Application source](app.py) · [Frontend source](frontend/main.jsx)

| Request | Success | Other responses |
| --- | --- | --- |
| `GET /` | `200`, web interface | |
| `POST /api/links` | `201`, with `code`, `short_url` and `url` | `422` for invalid input, `503` for database or code allocation failure |
| `GET /s/{code}` | `307`, destination in the `Location` header | `404` for unknown codes, `422` for malformed codes, `503` for database failure |
| `GET /health` | `200`, database query succeeds | `503` if the database query fails |
| `GET /docs` | `200`, interactive API documentation | |

## Delivery pipeline

**Figure 2. Build, test, publish and deploy**

> GitHub → Docker build → Compose and kind tests → GHCR → Ansible deployment

| Tool | Role in the project |
| --- | --- |
| Git and GitHub | Track source changes and pull requests. GitHub Actions runs the delivery workflow. |
| Docker and Docker Compose | Build one application image with a Node.js frontend stage and a non-root Python runtime. Compose runs the app and PostgreSQL locally with health checks and a named volume. |
| Playwright and k6 | Playwright checks the API, Chromium UI and Compose recovery. k6 measures performance and disruption recovery through the minikube Ingress. |
| kind and minikube | kind provides a temporary CI cluster. minikube provides Ingress, persistent storage and CPU metrics for local validation. |
| GHCR and Ansible | GHCR stores the release images. Ansible applies Kubernetes resources via `kubectl` and waits for both deployments to become ready. |

GitHub Actions runs on qualifying pushes and pull requests. The workflow excludes Markdown-only and `docs/`-only changes from branch pushes and pull requests. Both test jobs load the same Docker build artifact. Compose runs all 24 Playwright tests. The kind job applies the playbook twice, requires `changed=0` on the second run, and checks link creation and an exact `307` redirect through the API Service. On qualifying branch and version-tag pushes and on manual runs, the publish job waits for both suites and builds the release image for `linux/amd64` and `linux/arm64`. [CI workflow](.github/workflows/ci.yml)

The `c7148b0` release is available at `ghcr.io/sumukha-rao/url-shortener:sha-c7148b0`. The workflow also copies the official PostgreSQL image to `ghcr.io/sumukha-rao/postgres:17-bookworm`. A new commit-specific API tag changes the Deployment’s pod template and triggers a rollout. [CI release run](https://github.com/Sumukha-Rao/DevOps-PBL/actions/runs/47038963595)

## Kubernetes deployment

All workloads run in the `url-shortener` namespace. Ansible generates the database password once, stores it in the `shortener-db` Secret, and reuses it on subsequent runs. The API reaches PostgreSQL through the `db` Service at `db:5432`. The database uses one Deployment replica and the Recreate strategy. Its persistent volume claim retains stored links when the pod is replaced. [Ansible playbook](ansible/deploy.yml) · [Database manifest](k8s/database.yaml.j2)

The API Deployment uses a database-backed readiness probe and a TCP liveness probe. A separate health connection keeps probes independent of the request pool. Startup retries allow PostgreSQL to initialize, and a transaction-level advisory lock serializes schema setup. A five-second shutdown delay allows traffic to drain during a rollout. The HPA targets 65% of each pod’s 100m CPU request and scales from 2 to 8 replicas. At 8 replicas, the API can open up to 88 database connections, including the health connections. [API manifest](k8s/api.yaml.j2) · [Application source](app.py)

For local setup, deployment commands and the walkthrough, see the [README](README.md) and [demo guide](docs/DEMO.md).

## Validation results

| Environment | Result |
| --- | --- |
| Local Docker Compose, 3 December 2026 | 24 of 24 Playwright tests passed, including container recreation, data persistence, database outage and recovery. |
| GitHub Actions, commit `c7148b0` | All four jobs passed. CI built the app, ran Playwright on Compose, deployed to kind and published the release images. |
| minikube, 27 November 2026 | Ingress tests passed 22 of 22, with two Compose-specific tests skipped. The first playbook run reported `changed=3 failed=0`, and the second reported `changed=0`. |

The minikube tests used Kubernetes v1.37.0 with 4 CPUs and 4 GiB RAM. k6 shared the host and sent approximately 80% redirects and 20% link creation requests. The table reports p95 latency across both request types. [Stress test results](STRESS_TEST_RESULTS.md#7-after-fixes)

| k6 scenario | Requests | Failed | p95 |
| --- | ---: | ---: | ---: |
| Ramp to 100 virtual users, starting at 2 pods | 34,962 | 0 | 682 ms |
| Ramp repeat, starting at 2 pods | 34,075 | 0 | 672 ms |
| Spike to 300 users, starting at 2 pods | 13,602 | 1 | 3.40 s |
| Spike to 300 users, starting at 4 pods | 18,287 | 0 | 3.20 s |
| Ramp during an API rolling update | 31,353 | 0 | 1.04 s |
| Ramp during database pod replacement | 39,508 | 2 | 606 ms |

The HPA reached eight replicas under ramp load and returned to two approximately 6.5–7 minutes after traffic stopped. During database pod replacement, k6 recorded two `503` responses in a roughly five-second restart window. The database retained all 35,623 stored links. [HPA timeline](STRESS_TEST_RESULTS.md#3-hpa-replica-timeline) · [Disruption results](STRESS_TEST_RESULTS.md#7-after-fixes)

## Remaining work and limitations

- **Latency.** The earlier light-load run measured 179 ms p95 for redirects at five virtual users. The post-fix ramp measured 672–682 ms p95 across both request types. A redirect-only measurement at the ramp rate is still needed to verify the 200 ms PRD target.
- **Availability and access.** PostgreSQL uses a single pod and a persistent volume. The project has no configured database replication or backup policy. The demo Ingress uses HTTP, and link creation is open to anyone who can reach it.
- **PRD coverage.** TLS and the `X-Served-By` header remain open. The deployment uses a single Ansible playbook, while the PRD calls for separate roles and an inventory. CI performs the smoke test after deployment. [Product requirements](PRD.md)
