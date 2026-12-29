# the-project

The project app: a todo frontend, a todo backend, an hourly CronJob that adds a
random Wikipedia article to read, and the PostgreSQL database they share, running
in the `project` namespace of a Kubernetes cluster. A Gateway API `Gateway` and
`HTTPRoute` expose the app: `/` goes to the frontend, `/api` to the backend with
the `/api` prefix rewritten to `/`.

```
the-project/
├── kubernetes/
│   ├── base/                     kustomize base: namespace, Gateway, HTTPRoute
│   │   ├── postgres/             service.yaml, statefulset.yaml
│   │   ├── todo-cronjob/         hourly CronJob that adds a random Wikipedia todo
│   │   ├── todos/                frontend deployment, service, shared-data-pvc
│   │   └── todos-backend/        backend deployment and service
│   └── overlays/
│       └── dev/                  overlay; SOPS-encrypted secret.enc.yaml
├── todos/                        frontend source and Dockerfile
└── todos-backend/                backend source and Dockerfile
```

- **`todos/`** fetches the todo list from the backend pod-to-pod and renders it
  server-side on the `shared-data` volume's cached image.
- **`todos-backend/`** serves `GET /todos` and `POST /todos`.
- **the CronJob** (in `kubernetes/base/todo-cronjob/`) runs hourly, picks a random
  Wikipedia article, and posts `Read <URL>` to the backend's `POST /todos`. It
  needs no custom image: the script runs in stock `curlimages/curl`.

## Prerequisites

Needs `docker`, `kubectl`, `sops`, `age`, and a cluster with the Gateway API and
the `cilium` GatewayClass (the DOKS cluster created by
[`../doks/apply-cluster-state.sh`](../doks/apply-cluster-state.sh) has both).

## Secrets

The credentials are committed encrypted; the plaintext and the private key are not.

```bash
age-keygen -o ~/.config/sops/age/keys.txt                            # once per machine
sops kubernetes/overlays/dev/secret.enc.yaml                         # edit, re-encrypted on save
sops -d kubernetes/overlays/dev/secret.enc.yaml | kubectl apply -f - # apply
```

kubectl's built-in kustomize cannot run the `ksops` exec plugin, so the overlay
holds no generator: apply the overlay first (it creates the `project` namespace),
then apply the decrypted Secret. Encryption protects the git copy only; anyone
with read access to Secrets in the cluster can still print the values.

## Deploy

Images are pushed to Docker Hub as
`daduam0/dwk-the-project-todos-backend:<tag>` and
`daduam0/dwk-the-project-todos:<tag>`, and the Deployments are updated with
`kubectl set image`; `imagePullPolicy: IfNotPresent` means a changed tag is what
triggers the rollout and the pull.

```bash
cd the-project

TAG="$(git rev-parse --short HEAD)"
docker build -t "daduam0/dwk-the-project-todos-backend:$TAG" todos-backend
docker push "daduam0/dwk-the-project-todos-backend:$TAG"
docker build -t "daduam0/dwk-the-project-todos:$TAG" todos
docker push "daduam0/dwk-the-project-todos:$TAG"

kubectl create namespace project --dry-run=client -o yaml | kubectl apply -f -
sops -d kubernetes/overlays/dev/secret.enc.yaml | kubectl apply -f -
kubectl apply -k kubernetes/overlays/dev
kubectl -n project set image deployment/the-project-todos-backend \
    the-project-todos-backend="daduam0/dwk-the-project-todos-backend:$TAG"
kubectl -n project set image deployment/the-project-todos \
    the-project-todos="daduam0/dwk-the-project-todos:$TAG"
kubectl -n project rollout status statefulset/postgres-stset --timeout=300s
kubectl -n project rollout status deployment/the-project-todos-backend --timeout=180s
kubectl -n project rollout status deployment/the-project-todos --timeout=180s
```

The StatefulSet `rollout status` waits for the `pg_isready` readiness probe, so
the backend does not start against a database that is still coming up. Applying
the Secret before the overlay keeps Postgres out of
`CreateContainerConfigError`.

## Release pipeline

[`.github/workflows/the-project.yaml`](../.github/workflows/the-project.yaml)
runs on pushes to any branch and on `v*.*.*` tags. It builds and pushes both
images tagged `<branch-or-tag>-<commit-sha>` to Docker Hub, then deploys to DOKS:

1. writes the DOKS kubeconfig from the `KUBECONFIG_B64` secret;
2. logs in to Docker Hub and pushes `daduam0/dwk-the-project-todos-backend` and
   `daduam0/dwk-the-project-todos`;
3. picks the target namespace: `project` for `main` and tags, the branch name
   for any other branch (branch names must be valid Kubernetes namespace
   names);
4. decrypts `kubernetes/overlays/dev/secret.enc.yaml` with `sops`, rewrites the
   Secret's namespace and `DATABASE_URL` for the target namespace, and applies it;
5. sets the namespace and both images in the dev overlay with `kustomize edit`,
   applies `kustomize build`, and waits for the Postgres, backend and frontend
   rollouts in that namespace.

Each environment gets its own namespace, PVCs, database and `ns-<namespace>-gateway-lb`
load balancer. Deleting a branch triggers
[`delete-environment.yaml`](../.github/workflows/delete-environment.yaml), which
deletes the matching namespace (never `project`).

Repository secrets needed (Settings → Secrets and variables → Actions):

| Secret | Value |
| --- | --- |
| `KUBECONFIG_B64` | `doctl kubernetes cluster kubeconfig show dwk-cluster \| base64 -w0` |
| `DOCKER_PASSWORD` | Docker Hub access token for `daduam0` with push permission |
| `SOPS_AGE_KEY` | Contents of `~/.config/sops/age/keys.txt` |

The pipeline runs the same steps as the manual deploy above, so a local deploy
is still useful before pushing. The DOKS cluster ships Cilium with the `cilium`
GatewayClass, so no cluster addon is configured by the pipeline.

## Access

```bash
IP="$(kubectl -n project get gateway ns-project-gateway \
    -o jsonpath='{.status.addresses[0].value}')"
curl "http://$IP/"
curl "http://$IP/api/todos"
curl -X POST "http://$IP/api/todos" \
  -H 'Content-Type: application/json' -d '{"content":"hello"}'
```

## Notes

- The base is environment-independent; `kubernetes/overlays/dev` adds the
  environment-specific bits (the SOPS Secret). Render with
  `kubectl kustomize kubernetes/overlays/dev` and deploy with
  `kubectl apply -k kubernetes/overlays/dev`.
- The image cache lives on `shared-data-pvc` (a `PersistentVolumeClaim` in
  `kubernetes/base/todos/`, using the cluster's default storage class), so the
  cached image survives pod restarts. Todos live in the `data-postgres-stset-0`
  volume.
- The StatefulSet sets only `POSTGRES_PASSWORD`, so the image defaults to user
  `postgres` and database `postgres`. `DATABASE_URL` must agree, and addresses a
  single pod rather than the service:
  `postgres://postgres:<password>@postgres-stset-0.postgres-svc.project:5432/postgres`.
- The CronJob resolves `Special:Random` with curl's `%{redirect_url}` and posts
  `Read <URL>` to `the-project-todos-backend-svc:80`. Run it on demand with
  `kubectl -n project create job --from=cronjob/the-project-todo-cronjob manual-1`.
  If the URL exceeds the backend's 140-character limit the backend answers `400`;
  the Job logs the status and response but only fails on `5xx`.
- The backend logs every request plus the content of each accepted or rejected
  todo to stderr. Grafana Alloy collects all pod logs into Loki, so they can be
  queried in Grafana (`admin`/`admin`) under
  `{namespace="project", container="the-project-todos-backend"}`, e.g.
  `kubectl -n monitoring port-forward svc/grafana 3000:80`.

## DBaaS vs. DIY: DigitalOcean Managed Databases vs. in-cluster Postgres (exercise 3.9)

The two options compared here are:

- **DBaaS**: a managed **DigitalOcean Managed Database for PostgreSQL** cluster,
  reached from DOKS over the VPC private network (or, on older/allowlist-only
  setups, over the public endpoint with a trusted-source firewall rule and
  `sslmode=require`).
- **DIY**: the current setup, a `postgres:17.6-alpine` StatefulSet with a 1 Gi
  `volumeClaimTemplate` (`kubernetes/base/postgres/statefulset.yaml`), where the
  `do-block-storage` CSI driver provisions and attaches a DigitalOcean Block
  Storage volume. We own the image, the YAML, the backups and the upgrades.

### Initialization work

| | Managed Database (DBaaS) | DIY (StatefulSet + PVC) |
| --- | --- | --- |
| What we must do | Create the cluster (`doctl databases create <name> --engine pg --size … --region … --version 17`), create database and user, allow the DOKS VPC / node IPs to reach it, grant a scoped DO API token to whoever manages it, and point `DATABASE_URL` at the new host with `sslmode=require` and the DO CA certificate. Note the credentials differ from ours: user `doadmin`, database `defaultdb` instead of `postgres`/`postgres`, so the Secret and `DATABASE_URL` change. Done with `doctl`/Terraform, not `kubectl`. | Already done: the StatefulSet, headless `Service`, `pg_isready` readiness probe and the SOPS-encrypted password Secret are ~60 lines of YAML. `kubectl apply -k` and the PV is bound automatically; `kubectl rollout status` gates the backend on readiness. |
| Effort | Half a day up front, plus a DO API token, a firewall/VPC allowlist and a CA-cert mount that the rest of the project does not use yet. | Minutes, and no dependency outside the cluster. |
| Per-environment cost of setup | Either one billed cluster per environment, or one shared cluster with one database + user per branch namespace (`doctl databases db create`) and extra pipeline plumbing. | One StatefulSet + PVC per namespace, created by the same overlay the pipeline already applies. |

### Cost

| | Managed Database (DBaaS) | DIY (StatefulSet + PVC) |
| --- | --- | --- |
| Billing unit | Billed hourly (a partial hour counts as a full hour), while idle. From the pricing page: a Basic single-node cluster with 1 GiB RAM / 1 vCPU, 10 GiB disk is $15.15/month, 2 GiB / 1 vCPU / 30 GiB is $30.45, and 4 GiB / 2 vCPU / 60 GiB is $60.90; extra Standard storage is $0.215/GiB-month in 10 GiB steps. Standby nodes bill at the primary's rate, so high availability doubles the node cost (the smallest HA setup is a $30/month 2 GiB primary plus a matching $30/month standby). Advanced Edition starts at $130/month. Daily backups and PITR are included. | Only the volume ($0.10/GiB-month for DO Block Storage, so $0.10/month for our 1 GiB) plus the CPU/memory the pod reserves on nodes we already pay for. No separate service fee. |
| Capacity | Sized by tier; scale by changing the cluster size (a restart). Connection limits are per tier: 22 backend connections at 1 GiB RAM, 47 at 2 GiB, 97 at 4 GiB, with built-in PgBouncer connection pools available. Our single backend pod fits easily; more replicas would need pooling. | Sized by `resources.requests/limits` (currently 100m CPU / 128Mi request, 512Mi limit) and volume size (1 GiB, resizable via the PVC/StatefulSet). Too small a memory limit risks the OOM killer, and the DB shares a DOKS node with app pods. |
| Hidden cost | Egress if the backend and database are in different regions; DO's platform effort is priced into the service. | Engineering time: backups, restore drills, image upgrades, monitoring and incident response are all ours. |

A real cost driver in this repo is the branch preview pipeline: every branch
namespace currently gets its own Postgres at no extra cost. With a managed
database, the cheapest honest option is one shared cluster with a database per
branch (still billed once, but all branches share one failure domain and the
pipeline must create/drop databases), or one cluster per branch, which is
clearly more expensive than a few gigabytes of Block Storage.

### Maintenance and operations

| | Managed Database (DBaaS) | DIY (StatefulSet + PVC) |
| --- | --- | --- |
| Patching / upgrades | Minor and major version upgrades are a flag or a button inside a configurable maintenance window (`doctl databases maintenance-window`). | We own them. The image tag (`postgres:17.6-alpine`) is pinned, so security patches require a tag bump and rollout. A major upgrade needs `pg_upgrade` or a dump/restore; the PVC is kept across the rollout. |
| Availability | Optional standby nodes (up to two per cluster; clusters are capped at three nodes) with automatic failover and managed replication; the smallest single-node plan has no HA, and restoring a backup creates a new cluster. | Single replica: pod or node failure means downtime until the pod reschedules on another DOKS node and the volume reattaches. The StatefulSet is `replicas: 1` with no failover. |
| Monitoring / alerting | Built-in metrics, logs and alert policies in the DO control panel/API; no shell, so no `kubectl exec` into the DB. | Only the `pg_isready` readiness probe. Real metrics/alerts need a `postgres_exporter` sidecar wired into Prometheus/Grafana, and troubleshooting is `kubectl exec`/`kubectl logs`. |
| Configuration / extensions | `postgresql.conf` tuning is limited to what the plan exposes; only a supported subset of extensions is available and no superuser is granted (the default `doadmin` user and `defaultdb` database cannot be deleted or renamed). | Full superuser control over `postgresql.conf`, extensions and authentication; we also carry the risk of misconfiguring them. |
| Security | VPC-private access or a trusted-source IP allowlist, TLS enforced, password rotation through `doctl databases connection`. | Secret in a SOPS-encrypted file and in a Kubernetes Secret; in-cluster traffic is plaintext by default (no TLS) and password-based. |

### Backups and restore

| | Managed Database (DBaaS) | DIY (StatefulSet + PVC) |
| --- | --- | --- |
| Automated backups | Daily automated backups run once per day at a DO-chosen time, retained 7 days, included at no additional cost; stored by DigitalOcean outside the cluster. Destroying the cluster destroys its backups. | None today. The only copy of the data is the `data-postgres-stset-0` volume, and deleting the namespace deletes it. We must add a backup mechanism ourselves. |
| Point-in-time recovery | Included for the same 7-day retention window; restoring to a timestamp creates a new cluster (panel or API/`doctl` fork), which then bills at standard rates — no scripts to maintain. | Requires continuous WAL archiving to Spaces (`pgBackRest`/WAL-G) running next to the database, plus a tested restore procedure. |
| Manual backup / snapshots | Restore any of the 7-day backups to a new cluster with one command or button; the backup lives in DigitalOcean's storage until the cluster is destroyed. | `pg_dump`/`pg_basebackup` in a CronJob to a DO Spaces bucket (own credentials, retention, restore script), or a CSI `VolumeSnapshot` of the `do-block-storage` PVC ($0.06/GiB-month, region-scoped, restore = a new PVC). |
| Ease of use / confidence | High: backup, retention, restore and versioning are managed; a restore can be drilled in minutes. | Low by default: an untested cron script and a volume snapshot that lives in the same account/region provide weak protection; backups are real work and easy to get wrong. |

Prices and limits above were checked against DigitalOcean's pricing and
documentation pages on 2026-12-29: [Managed Databases
pricing](https://www.digitalocean.com/pricing/managed-databases), [PostgreSQL
pricing details](https://docs.digitalocean.com/products/databases/postgresql/details/pricing/),
[PostgreSQL limits](https://docs.digitalocean.com/products/databases/postgresql/details/limits/),
[restore from backups](https://docs.digitalocean.com/products/databases/postgresql/how-to/restore-from-backups/),
and [Volumes pricing](https://www.digitalocean.com/pricing/volumes). Prices change
over time, so re-check before relying on them.

### Verdict for this project

The dataset is a todo list with a handful of rows, one writer pod and no
compliance requirement, so the managed database's strongest features (standby
failover, PITR, managed patching) are mostly unused, while its per-cluster cost
and the branch-preview multiplication hurt our pipeline. The DIY StatefulSet is
the right default here. The one real gap is backups: adding a scheduled
`pg_dump` to a Spaces bucket (or a CSI `VolumeSnapshot`) with a documented,
tested restore is what would close it. A DO Managed Database becomes worth it
once the data matters enough to justify paying for point-in-time recovery,
failover and someone else's maintenance.
