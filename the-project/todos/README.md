# the-project/todos

The todos app frontend: serves server-rendered HTML and the daily image.
It depends on [the-project/todos-backend](../todos-backend) for the todo list.

- The page fetches the todo list from the backend pod-to-pod via `TODO_API_URL` and renders it server-side.
- The form submits to `/api/todos`, which the `HTTPRoute` routes to the backend's `POST /todos` (a `URLRewrite` filter replaces the `/api` prefix with `/`).

## Prerequisites

See [../README.md](../README.md); the cluster needs the Gateway API and the
`cilium` GatewayClass.

## Build and deploy

See [../README.md](../README.md) for the full sequence, which also deploys the
backend and the database first. From this directory:

```bash
docker build -t daduam0/dwk-the-project-todos:$TAG .
docker push daduam0/dwk-the-project-todos:$TAG
kubectl apply -k ../kubernetes/overlays/dev
kubectl -n project set image deployment/the-project-todos \
    the-project-todos=daduam0/dwk-the-project-todos:$TAG
```

The frontend requires `TODO_API_URL` to be set; the deployment manifest points it at `http://the-project-todos-backend-svc:80`.

## Access the app

Once deployed, open `http://$IP` (where `IP` is the address of the
`ns-project-gateway` Gateway in namespace `project`) in your browser or run:

```bash
curl "http://$IP"
```

The todo list is rendered server-side from the backend API. Adding a todo posts to `/api/todos`, which the `HTTPRoute` routes to the backend.

## Access the API directly

The backend API is exposed under `/api` through the same `HTTPRoute`:

```bash
curl "http://$IP/api/todos"
```
