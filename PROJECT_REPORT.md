# Project 23 | Containerized URL Shortener Platform

## Objective

Build a web application that turns a long HTTP or HTTPS URL into a compact link. Develop locally with Docker Compose and deploy to Kubernetes with Ansible. Each API replica should resolve the same links, and the database should preserve them when containers are replaced. Every change is tested automatically and published as a container image before it is deployed.

## Delivery pipeline

```
 Developer
    │  git push
    ▼
 Git + GitHub ─────────── source code, branches, pull requests
    │  triggers
    ▼
 GitHub Actions (CI) ──── .github/workflows/ci.yml
    │
    ├─ Docker ─────────── build the image once
    ├─ Playwright ─────── 24 browser and API tests on Docker Compose
    ├─ Ansible + kind ─── deploy to a throwaway Kubernetes cluster and smoke test
    │
    │  only if all tests pass, and only for pushes
    ▼
 GHCR ─────────────────── ghcr.io/sumanthbhegde/url-shortener:sha-<commit>
    │                     ghcr.io/sumanthbhegde/postgres:17-bookworm
    │  ansible-playbook ... -e app_image=...:sha-<commit>
    ▼
 Kubernetes on minikube
    Ingress ─▶ API Service ─▶ 2 to 8 API pods (HPA) ─▶ db Service ─▶ PostgreSQL + PVC
```

## What each tool does

Listed in the order a change passes through them.

| Stage | Tool | Role in this project | Files |
| --- | --- | --- | --- |
| Source control | Git and GitHub | Version history, feature branches, pull requests into `main` | whole repository |
| Continuous integration | GitHub Actions | Builds, tests, deploys to a test cluster and publishes images on every push | `.github/workflows/ci.yml` |
| Functional testing | Playwright | Drives a real Chromium browser and calls the REST API | `e2e/` |
| Load testing | k6 | Simulates up to 300 concurrent users to exercise scaling and rollouts | `scripts/loadtest.js` |
| Packaging | Docker | Builds one image holding the API and the compiled web client | `Dockerfile`, `.dockerignore` |
| Local runtime | Docker Compose | Runs the app and PostgreSQL together on a developer machine | `compose.yaml` |
| Image registry | GitHub Container Registry (GHCR) | Stores tested images so any cluster can pull them | published by CI |
| Deployment automation | Ansible | Deploys the whole stack to a cluster with one idempotent command | `ansible/deploy.yml` |
| Orchestration | Kubernetes | Runs, heals, connects and scales the containers | `k8s/` |
| Local cluster | minikube | Single-node Kubernetes for development, stress tests and the demo | |
| CI cluster | kind | Throwaway Kubernetes created inside each CI run | `ci.yml` |
| Routing | Ingress (ingress-nginx) | One HTTP entry point, `shortener.test`, for the client, API and redirects | `k8s/api.yaml.j2` |
| Autoscaling | Horizontal Pod Autoscaler and Metrics Server | Adds and removes API pods based on CPU use | `k8s/api.yaml.j2` |

### Git and GitHub: source control

- All code, manifests, the playbook, tests and documentation are versioned in Git and hosted on GitHub (`SumanthBHegde/DevOps-PBL`, a fork of the team repository).
- Work happens on feature branches and reaches `main` through pull requests.
- A push is the event that starts CI, and each image is tagged with the commit it was built from, so every running pod can be traced back to a commit.

### GitHub Actions: continuous integration

The workflow runs on every push and pull request, except changes to Markdown files or `docs/` only. It has four jobs:

| Job | What it does |
| --- | --- |
| Build image | Builds the image with Docker Buildx, using the GitHub Actions cache. The two test jobs reuse this exact image, so the image that is tested is the image that ships. |
| Playwright on Compose | Starts the stack with Docker Compose and runs all 24 Playwright tests, including the two that stop the database and recreate containers. |
| Ansible deploy on kind | Creates a kind cluster, deploys with the Ansible playbook, runs the playbook again and fails unless it reports `changed=0`, then creates a link through the API Service and checks for a `307` to the right destination. |
| Publish images to GHCR | Runs only for pushes, and only when both test jobs pass. Builds the image for `linux/amd64` and `linux/arm64`, pushes it to GHCR, and copies `postgres:17-bookworm` to GHCR. |

Pull requests run the first three jobs and publish nothing. CI logs in to GHCR with the per-run `GITHUB_TOKEN`, so no registry password is stored, and only the publish job has permission to write packages.

### Playwright: functional testing

Playwright tests the running application from the outside, the way a user or client would.

| File | Tests | Covers |
| --- | --- | --- |
| `api.spec.js` | 15 | Health, link creation, exact redirects, rejected schemes and credentials, `404` and `422` codes, API docs, code uniqueness |
| `ui.spec.js` | 7 | Page loads without errors, shorten and copy, redirect, error messages, mobile layout |
| `docker.spec.js` | 2 | Links survive recreating both containers; `503` while the database is down, then recovery |

CI runs all 24 on every push. The same suite runs against Kubernetes with `BASE_URL=http://shortener.test`, where the two Docker-only tests are skipped.

### k6: load testing

`scripts/loadtest.js` sends a mix of 80% redirects and 20% link creations. The `ramp` profile grows from 10 to 100 virtual users over about three minutes, and the `spike` profile jumps to 300. It is run by hand against the Ingress, because it needs a real cluster with autoscaling. It found the database and rollout bugs described in `STRESS_TEST_RESULTS.md`.

### Docker and Docker Compose: packaging and local runtime

- **Multi-stage build.** Stage one compiles the React bundle with Node.js 22. Stage two installs the Python dependencies on Python 3.12 and copies in `app.py` and the bundle. Node.js is not in the final image.
- **Multi-platform.** The bundle stage runs on the build machine's own platform (`--platform=$BUILDPLATFORM`), so CI can build the arm64 image quickly.
- **Hardening.** The container runs as user `10001`, not root. Python and JavaScript dependencies are pinned to exact versions. Uvicorn's keep-alive (75 s) is longer than the Ingress's (60 s) to prevent connection resets.
- **Compose** starts PostgreSQL first, waits for `pg_isready`, then starts the app, which is healthy when `/health` answers. Data is kept in the `pgdata` volume, and the app port is bound to `127.0.0.1` only.

### GHCR: image registry

| Image | Tags |
| --- | --- |
| `ghcr.io/sumanthbhegde/url-shortener` | `sha-<commit>` for every push, the branch name, `latest` for `main`, and `1.2.3` for a Git tag `v1.2.3` |
| `ghcr.io/sumanthbhegde/postgres` | `17-bookworm`, an exact copy of the official image with the same digest |

Both packages are public, so a cluster pulls them without credentials. Deployments use the immutable `sha-` tags, because the API Deployment's `imagePullPolicy: IfNotPresent` would not fetch a new image under a reused tag such as `latest`. Copying PostgreSQL means the cluster pulls every image from one registry and is not subject to Docker Hub's anonymous pull limit.

### Ansible: deployment automation

`ansible/deploy.yml` runs on the operator's machine and drives the cluster through `kubectl`, so it needs no Kubernetes Python library or extra Ansible collection.

1. Checks that `kube_context` and `app_image` were given.
2. Creates the `url-shortener` namespace.
3. Creates the `shortener-db` Secret with a random 40-character password, only if it does not exist yet. The password is never printed (`no_log`).
4. Renders the Jinja2 templates `database.yaml.j2` and `api.yaml.j2` and applies them.
5. Waits until the database and API rollouts are complete.

A first deployment reports `changed=3`. A repeat run reports `changed=0`, so the playbook is idempotent and safe to rerun. A release is the same command with a new `app_image` tag, which triggers a rolling update. Variables: `kube_context`, `app_image`, `db_image` (default `postgres:17-bookworm`), `ingress_host` (default `shortener.test`) and `ingress_class` (default `nginx`).

### Kubernetes: orchestration

All objects live in the `url-shortener` namespace.

| Object | Name | Purpose |
| --- | --- | --- |
| Secret | `shortener-db` | Database password, read by PostgreSQL and the API |
| Service | `db` | Stable DNS name for PostgreSQL. The API connects to `db:5432`, so no IP address is configured anywhere. |
| PersistentVolumeClaim | `shortener-data` | 1 GiB disk that keeps the links when the database pod is replaced |
| Deployment | `shortener-db` | One PostgreSQL pod with the `Recreate` strategy, so two database pods never share the disk |
| Deployment | `shortener-api` | The API pods: readiness probe on `/health`, TCP liveness probe, 100m CPU and 96Mi memory requests, a 5 s `preStop` delay for clean rollouts, and a pool of at most 10 database connections per pod |
| Service | `shortener-api` | Spreads traffic across ready API pods |
| HorizontalPodAutoscaler | `shortener-api` | Scales the API Deployment (see below) |
| Ingress | `shortener` | Routes `shortener.test` to the API Service |

Kubernetes restarts failed pods, replaces deleted ones, sends traffic only to pods that pass their readiness probe, and performs rolling updates when the image changes.

### minikube and kind: the clusters

- **minikube** is the cluster for development, the stress tests and the demo. It needs four add-ons: `storage-provisioner` and `default-storageclass` for the PVC, `metrics-server` for the HPA, and `ingress` for ingress-nginx. Images either come from GHCR or are copied in with `minikube image load`.
- **kind** ("Kubernetes in Docker") is created fresh inside each CI run and discarded afterwards. It proves that the playbook deploys, that a second run changes nothing, and that the API reaches the database by Service name. It has no Ingress controller or Metrics Server, so routing and autoscaling are verified on minikube instead.

### Ingress and HPA: routing and autoscaling

- **Ingress.** ingress-nginx receives every request for `shortener.test` and forwards it to the `shortener-api` Service. Because the original host name is passed through, short links come out as `http://shortener.test/s/<code>`.
- **HPA.** It keeps between 2 and 8 API pods and targets 65% average CPU, measured against each pod's 100m request. Metrics Server provides the CPU figures. Above the target it adds pods; when load stops it waits out the default five-minute stabilization window before removing them. The Deployment sets no replica count, so Ansible never overrides the HPA.
- **Connection budget.** Eight pods with 10 pooled connections plus one health connection each use 88 connections, below PostgreSQL's default limit of 100.

## Application architecture

| Component | Responsibility |
| --- | --- |
| React and Vite | Collect a destination URL, show the resulting short link, and copy it to the clipboard |
| FastAPI and Uvicorn | Serve the built frontend, validate requests, generate link codes, and issue redirects |
| PostgreSQL 17 | Store each code and destination in the `links` table |

FastAPI serves the bundle and the API on the same origin, so the client needs no separate web server and no cross-origin configuration.

## Request flow

1. React sends a JSON destination to `POST /api/links`.
2. FastAPI validates the URL and generates an eight-character alphanumeric code with Python's `secrets` module.
3. PostgreSQL enforces uniqueness through the code's primary key. The API retries a code collision before returning an error.
4. The browser displays the returned short link. Requests to that link look up its code and receive an HTTP redirect to the stored destination.

| Method and path | Successful result | Other outcomes |
| --- | --- | --- |
| `GET /` | React application | |
| `POST /api/links` | `201` with the code, short URL, and destination | `422` for invalid destinations, `503` if code allocation is exhausted or the database is unreachable |
| `GET /s/{code}` | `307` with the destination in the `Location` header | `404` for unknown codes, `422` for malformed codes, `503` if the database is unreachable |
| `GET /health` | `200` when the app can query its table | `503` when the database query fails |

## Deployment scope

On Kubernetes the browser reaches the React client through the Ingress. The client calls the same origin, and FastAPI connects to PostgreSQL using Service DNS. Every API pod reads and writes the same link table. A PostgreSQL transaction-level advisory lock serializes schema initialization when pods start together, and each pod retries for up to 30 seconds if the database is not ready yet.

The database Deployment uses the Recreate strategy and a persistent volume claim. A replacement database pod reuses the data, with a few seconds of downtime during the replacement. The HPA scales only the stateless API tier. Ansible reuses the existing database credential on later runs.

The Ingress serves HTTP. Anyone who can reach the service can create a short link. A public deployment would need a public origin, HTTPS, and measures to handle abuse. The application stores link mappings only.

## Validation results

### Continuous integration

GitHub Actions run 46717676834 on commit `13433a2`:

| Job | Result |
| --- | --- |
| Build image | Passed |
| Playwright on Compose | 24 of 24 passed |
| Ansible deploy on kind | First run `changed=3 failed=0`; second run `changed=0`; created link redirected with `307` |
| Publish images to GHCR | Pushed `url-shortener:sha-13433a2` for amd64 and arm64, and `postgres:17-bookworm`. Both pull anonymously. |

### Kubernetes on minikube

Tested on minikube v1.39.0 (Kubernetes v1.37.0, 4 CPUs, 4 GiB) with all four add-ons, after the fixes on 27 Nov 2026. Full details are in `STRESS_TEST_RESULTS.md`.

| Check | Result |
| --- | --- |
| Deploy with Ansible on a fresh namespace | `changed=3 failed=0`, no pod restarts; second run `changed=0` |
| Service discovery | `db` resolves to the `db` Service's ClusterIP from every API pod |
| Playwright through the Ingress | 22 passed, 2 Docker-only tests skipped |
| k6 ramp, 10 to 100 users | 34,962 requests at 208 req/s, 0 failed, p95 682 ms |
| k6 spike, 300 users | Starting from 2 pods: 13,602 requests, 1 failed (0.007%). Starting from 4 pods: 18,287 requests, 0 failed, p95 3.20 s |
| HPA scale-out | First extra pod about 60 s after real load began, 8 pods about 20 s later |
| HPA scale-in | Back to 2 pods 6.5 to 7 minutes after load stopped |
| Rolling update with Ansible under ramp load | 31,353 requests, 0 failed |
| Database pod deleted under load | 39,508 requests, 2 failed during the 5 s restart; all 35,623 links kept |

### Docker Compose

| Check | Result |
| --- | --- |
| Build the React bundle and application image | Passed |
| Start PostgreSQL and the app and wait for both health checks | Passed |
| Create a link in Chromium, copy it, and check its redirect | Passed |
| Create a link through the REST API and verify the exact redirect destination | Passed |
| Reject unsupported URL schemes and embedded credentials | Passed |
| Return the documented status for unknown and malformed codes | Passed |
| Recreate both containers and resolve a previously created link using the retained volume | Passed |
| Return `503` while the database is stopped and recover when it returns | Passed |

## Known limitations

- **Redirect latency.** Under the ramp load, p95 latency is 606 to 682 ms on a 4-CPU laptop that also runs the load generator, above the 200 ms target.
- **HPA reaction time.** With minikube's default 60-second metrics resolution, the HPA reacts about a minute after a spike starts. Lowering the resolution to 15 seconds, as the README describes, shortens this.
- **Not built yet.** HTTPS on the Ingress, an `X-Served-By` header to show which pod answered, and a split of the playbook into an inventory file and roles.
- **Single database.** PostgreSQL runs as one pod without replication or backups.
