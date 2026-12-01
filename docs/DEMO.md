# Demo Guide: URL Shortener on Kubernetes (Project 23)

This is a step-by-step script for showing the project live in about 15 minutes. It starts from a GitHub push and ends with the app scaling and upgrading under load, with no failed requests.

Each step says what to run, what the audience should see, and one or two sentences to say. If a word is new, look it up in [section 3 of the project guide](PROJECT_GUIDE.md#3-words-you-will-see).

---

## Contents

1. [What the demo shows](#1-what-the-demo-shows)
2. [One-time preparation](#2-one-time-preparation)
3. [30 minutes before the demo](#3-30-minutes-before-the-demo)
4. [The demo, step by step](#4-the-demo-step-by-step)
5. [After the demo](#5-after-the-demo)
6. [If something goes wrong](#6-if-something-goes-wrong)
7. [Questions you may be asked](#7-questions-you-may-be-asked)

---

## 1. What the demo shows

| # | Step | Time | Brief item it proves |
|---|---|---|---|
| 1 | The pipeline: CI tests every push and publishes images to GHCR | 2 min | Docker, automation |
| 2 | One Ansible command deploys everything, and a second run changes nothing | 2 min | Ansible |
| 3 | Use the app in the browser through the Ingress | 1 min | Client, API, database, Ingress |
| 4 | The API finds the database by name | 1 min | Kubernetes service discovery |
| 5 | A deleted API pod comes back; a deleted database pod keeps its data | 2 min | Kubernetes self-healing, persistence |
| 6 | Under load, the HPA adds pods, and an upgrade rolls out with zero failed requests | 5 min | HPA, rolling updates |
| 7 | Wrap up | 1 min | |

Everything the cluster runs comes from GHCR (GitHub Container Registry). Nothing is built on the demo laptop.

---

## 2. One-time preparation

Do these once, a day or more before the demo.

### 2.1 Install the tools

| Tool | Check it with |
|---|---|
| Docker | `docker version` |
| minikube | `minikube version` |
| kubectl | `kubectl version --client` |
| ansible-core | `ansible-playbook --version` |
| GitHub CLI (optional, for finding image tags) | `gh --version` |

The commands below are for Linux (we tested on Ubuntu 24.04). On Windows, run everything inside WSL 2. On Windows and macOS, see [the note in 3.4](#34-point-shortenertest-at-the-cluster).

### 2.2 Make sure CI is green

Open **https://github.com/SumanthBHegde/DevOps-PBL/actions**. The latest run on `main` must have a green tick on all four jobs: **Build image**, **Playwright on Compose**, **Ansible deploy on kind** and **Publish images to GHCR**.

### 2.3 Check that anyone can pull the images

minikube has no GitHub password, so the two GHCR packages must be public. They are linked to the public repository and are already public. Check it; this must succeed without `docker login`:

```sh
docker logout ghcr.io
docker pull ghcr.io/sumanthbhegde/postgres:17-bookworm
```

If it says `denied` or `unauthorized`, make the package public. Do this for **url-shortener** and for **postgres**:

1. Open **https://github.com/SumanthBHegde?tab=packages**.
2. Open the package, then **Package settings** in the right-hand column.
3. Under **Danger Zone**, choose **Change visibility**, then **Public**.

### 2.4 Rehearse once

Run sections 3 and 4 from start to finish at least once on the demo laptop. The first run downloads images and finds problems while there is still time to fix them.

---

## 3. 30 minutes before the demo

### 3.1 Choose the two image versions

The upgrade in step 6 moves the app from an older image to a newer one. Each green CI run on `main` publishes an image tagged `sha-` plus the first seven characters of its commit. List the last two:

```sh
gh run list -R SumanthBHegde/DevOps-PBL --workflow ci.yml --branch main \
  --status success --limit 2 --json headSha,displayTitle \
  --jq '.[] | "sha-\(.headSha[:7])  \(.displayTitle)"'
```

Without the GitHub CLI, open the two newest green runs on the Actions page. Each run's **Summary** shows its tag and the exact deploy command.

Set these variables in **every terminal** you will use (the newer tag goes in `NEW_TAG`):

```sh
export REGISTRY=ghcr.io/sumanthbhegde
export OLD_TAG=sha-xxxxxxx
export NEW_TAG=sha-yyyyyyy
export K="kubectl --context minikube -n url-shortener"
```

If `main` has only one green run so far, use the `sha-` tag of any other green run, such as one from the `ci/github-actions-ghcr` branch. The upgrade works the same way.

### 3.2 Start a fresh cluster

```sh
minikube delete                       # start from nothing
minikube start --cpus 4 --memory 4g
minikube addons enable storage-provisioner
minikube addons enable default-storageclass
minikube addons enable metrics-server
minikube addons enable ingress
```

### 3.3 Make the HPA react faster

minikube's metrics-server measures CPU every 60 seconds, so the HPA reacts slowly. Change it to 15 seconds:

```sh
kubectl --context minikube -n kube-system patch deployment metrics-server --type=json -p "[{\"op\":\"replace\",\"path\":\"/spec/template/spec/containers/0/args\",\"value\":$(kubectl --context minikube -n kube-system get deploy metrics-server -o jsonpath='{.spec.template.spec.containers[0].args}' | sed 's/--metric-resolution=60s/--metric-resolution=15s/')}]"
```

### 3.4 Point `shortener.test` at the cluster

```sh
echo "$(minikube ip) shortener.test" | sudo tee -a /etc/hosts
```

Remove any older `shortener.test` line first, because the minikube IP can change after `minikube delete`.

> **Windows and macOS.** With minikube's Docker driver, the `minikube ip` address cannot be reached from your computer. Run `minikube tunnel` in its own terminal and leave it open, and map `127.0.0.1 shortener.test` instead (on Windows, in `C:\Windows\System32\drivers\etc\hosts`, edited as Administrator). In the k6 command in step 6, use `-e TARGETS=http://host.docker.internal` and drop `--network host`.

### 3.5 Pre-download the images

This copies the images from GHCR into minikube now, so the demo never waits on the network:

```sh
minikube image pull "$REGISTRY/url-shortener:$OLD_TAG"
minikube image pull "$REGISTRY/url-shortener:$NEW_TAG"
minikube image pull "$REGISTRY/postgres:17-bookworm"
docker pull grafana/k6
```

### 3.6 Lay out the screen

| Window | What it shows |
|---|---|
| Browser tab 1 | The latest green CI run on the Actions page |
| Browser tab 2 | **https://github.com/SumanthBHegde?tab=packages** |
| Browser tab 3 | `http://shortener.test` (it fails to load until step 2) |
| Terminal 1 | Where you type the commands |
| Terminal 2 | `$K get pods -w` (start it after step 2) |
| Terminal 3 | `$K get hpa -w` (start it after step 2) |

Use a large terminal font. Run `clear` before you start.

---

## 4. The demo, step by step

### Step 1: The pipeline (2 min)

**Show browser tab 1**, the green CI run. Point at the four jobs in the graph.

> "Every push to GitHub runs this pipeline. It builds the image once, then tests that exact image two ways: 24 Playwright browser and API tests on Docker Compose, and a real deployment with our Ansible playbook to a temporary Kubernetes cluster. Only if both pass does it publish the image."

Scroll down to the run's **Summary**. It lists the image tags and the deploy command.

**Show browser tab 2**, the packages page. Open **url-shortener** and point at the `sha-` tags, then the **OS / Arch** tab, which lists `linux/amd64` and `linux/arm64`.

> "Each image is tagged with the commit it was built from, so we always know exactly what is running. CI also copies the PostgreSQL image here, so the cluster pulls everything from one registry."

### Step 2: Deploy with one command (2 min)

In terminal 1, deploy the **older** image:

```sh
ansible-playbook -i localhost, ansible/deploy.yml -e kube_context=minikube \
  -e app_image="$REGISTRY/url-shortener:$OLD_TAG" \
  -e db_image="$REGISTRY/postgres:17-bookworm"
```

**You should see** six tasks, then `PLAY RECAP` with `changed=3` (the namespace, the password Secret, and the manifests) and `failed=0`. It takes about a minute because it waits for the pods to be ready.

> "One command created the namespace, a random database password, the database with its own disk, the API, the autoscaler and the Ingress, and waited until everything was healthy."

Now run **the same command again**.

**You should see** `changed=0`.

> "Running it again changes nothing, because everything already matches. That is idempotency, so the playbook is safe to run any time."

Start the two watch windows now: `$K get pods -w` in terminal 2 and `$K get hpa -w` in terminal 3.

Show what is running and where it came from:

```sh
$K get deploy,svc,pvc,ingress,hpa
$K get deploy -o wide          # the IMAGES column shows ghcr.io/...
```

### Step 3: Use the app (1 min)

**Show browser tab 3** and refresh `http://shortener.test`.

1. Paste `https://github.com/SumanthBHegde/DevOps-PBL` and press **Shorten**.
2. Press **Copy**, open a new tab, paste, press Enter. You land on the GitHub page.
3. Make two or three more links. You will use them in step 5.

Show the redirect from the terminal:

```sh
curl -i http://shortener.test/s/<code>     # use a code from the page
```

**You should see** `HTTP/1.1 307 Temporary Redirect` and the long URL in the `location` header.

> "The browser talks to the Ingress, the Ingress sends it to the API Service, and the Service picks one of the API pods."

### Step 4: Service discovery (1 min)

```sh
$K exec deploy/shortener-api -- printenv DATABASE_URL
$K exec deploy/shortener-api -- python -c "import socket; print(socket.gethostbyname('db'))"
$K get svc db
```

**You should see** that the API connects to host `db`, and that `db` resolves to the same address as the CLUSTER-IP of the `db` Service.

> "No IP address is written anywhere. The API asks Kubernetes' DNS for `db`, and the Service forwards to whichever pod runs PostgreSQL right now."

### Step 5: Self-healing and persistence (2 min)

**Self-healing.** Delete one API pod and watch terminal 2:

```sh
$K delete $($K get pod -l app=shortener-api -o name | head -1)
```

**You should see** the pod go to `Terminating` and a new one appear and become `1/1 Running` within seconds.

> "The Deployment says 'keep at least two copies'. When one disappears, Kubernetes makes a new one."

**Persistence.** Count the links, delete the database pod, and count again:

```sh
$K exec deploy/shortener-db -- psql -U shortener -d shortener -c 'select count(*) from links'
$K delete pod -l app=shortener-db
$K rollout status deploy/shortener-db
$K exec deploy/shortener-db -- psql -U shortener -d shortener -c 'select count(*) from links'
```

**You should see** the same count before and after. Open one of the short links from step 3 again; it still works.

> "The database pod was destroyed, but its data lives on a PersistentVolumeClaim. The new pod attached the same disk."

### Step 6: Load, autoscaling and a zero-downtime upgrade (5 min)

In terminal 1, start the load test. It runs for about 3 minutes and ramps from 10 to 100 simulated users:

```sh
docker run --rm --network host \
  -e TARGETS="http://$(minikube ip)" -e HOST=shortener.test -e PROFILE=ramp \
  -i grafana/k6 run - < scripts/loadtest.js
```

**Watch terminal 3.** Within about a minute, `TARGETS` climbs above `65%` and `REPLICAS` rises from 2 towards 8. Terminal 2 shows the new pods starting.

> "The HPA watches CPU. Above 65% of what each pod asked for, it adds API copies, up to eight."

**While k6 is still running**, open a fourth terminal (set the variables from 3.1 again) and deploy the **newer** image:

```sh
ansible-playbook -i localhost, ansible/deploy.yml -e kube_context=minikube \
  -e app_image="$REGISTRY/url-shortener:$NEW_TAG" \
  -e db_image="$REGISTRY/postgres:17-bookworm"
```

**Watch terminal 2.** New pods start, become ready, and only then do old pods terminate, a few at a time.

> "This is a rolling update. Each old pod keeps serving for five seconds after it is told to stop, so the Ingress has time to stop sending it requests."

When k6 finishes, point at its summary in terminal 1:

**You should see** `http_req_failed` at or very close to `0.00%`. In our stress tests, about 31,000 requests ran during an upgrade with 0 failures.

Confirm the new version is running:

```sh
$K get deploy shortener-api -o wide       # IMAGES now shows $NEW_TAG
```

> "We scaled from two to eight pods and replaced every one of them with a new version, under load, and no user saw an error."

### Step 7: Wrap up (1 min)

> "A push to GitHub is tested on Compose and on a real Kubernetes cluster, then published to GHCR. Ansible deploys it with one command. Kubernetes finds the database by name, heals itself, keeps data on a persistent disk, scales with load and upgrades without downtime."

The HPA scales back to 2 pods about 5 minutes after the load stops. You do not need to wait for it.

---

## 5. After the demo

```sh
kubectl --context minikube delete namespace url-shortener   # removes the app and all links
minikube stop                                               # or: minikube delete
```

Remove the `shortener.test` line from your hosts file if you no longer need it.

---

## 6. If something goes wrong

| What you see | Likely reason | What to do |
|---|---|---|
| Pods show `ErrImagePull` or `ImagePullBackOff` | The GHCR package is still private, or the tag does not exist | Check 2.3. Check the tag on the packages page. Run `$K describe pod <name>` and read the Events at the bottom. |
| No internet at the venue | GHCR cannot be reached | If you did 3.5, the images are already inside minikube and the demo works offline, except k6 (pull it beforehand too). Otherwise build locally: `docker build -t url-shortener:local . && minikube image load url-shortener:local`, and deploy with `-e app_image=url-shortener:local` and no `db_image`. |
| A `sha-` tag is missing from GHCR | That commit only changed Markdown or `docs/`, so CI skipped it, or its run failed | Use a tag from a green run (3.1). |
| `http://shortener.test` does not load | Hosts entry missing or old, or the Ingress add-on is still starting | Check the hosts file against `minikube ip`. Run `kubectl --context minikube -n ingress-nginx get pods`. On Windows and macOS, check `minikube tunnel` is running. |
| HPA shows `<unknown>` | metrics-server is still collecting its first numbers | Wait 1 to 2 minutes. Start the load test only when it shows a percentage. |
| HPA does not scale | Metrics still every 60 s, or the laptop has spare CPU | Redo 3.3. Use `PROFILE=spike` for more load. |
| The second playbook run shows `changed=1` or more | Something was changed by hand in between | Run it once more; it should then report `changed=0`. |
| The database refuses its password | The Secret was deleted but the disk was kept | `kubectl --context minikube delete namespace url-shortener` and deploy again (this deletes all links). |

More fixes are in [section 13 of the project guide](PROJECT_GUIDE.md#13-when-something-goes-wrong).

---

## 7. Questions you may be asked

**Why GHCR and not `minikube image load`?** `image load` only works for one local cluster. With a registry, any cluster can pull the image, and every image is tied to a tested commit. Local builds with `image load` still work for development.

**Why `sha-` tags and not `latest`?** The API Deployment downloads an image only if the node does not have it yet. Redeploying `latest` would keep running the old image. A new tag is a new name, which also triggers the rolling update.

**Why copy PostgreSQL into GHCR?** So the cluster pulls everything from one place, and to avoid Docker Hub's download limit for anonymous users. It is a byte-for-byte copy of the official image.

**How does CI log in to GHCR?** With the `GITHUB_TOKEN` that GitHub creates for each run. There is no stored password, and only the publish job may write packages.

**What happens to a pull request?** It runs the build and both test jobs but publishes nothing. Only pushes publish images.

**Why is the database not scaled?** PostgreSQL is a single writer. Running two copies on one disk would corrupt it, so the database Deployment uses one replica and the `Recreate` strategy.

**Is this production ready?** Not fully. HTTPS on the Ingress, a highly available database and backups are not done. See [section 14 of the project guide](PROJECT_GUIDE.md#14-what-is-not-done-yet).
