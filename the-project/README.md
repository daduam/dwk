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
