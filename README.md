# Online Bookstore

React/Vite → Nginx frontend → Express backend → PostgreSQL PVC. Prometheus scrapes the backend, kubelet/cAdvisor and kube-state-metrics. Grafana provisions its data source, dashboard and alert.

## Prerequisites

Docker Desktop with Linux containers, Kubernetes enabled, kubectl, Git, and a Docker Hub account. Verify with `docker info` and `kubectl get nodes`.

## Build and publish

In PowerShell, from this directory:

```powershell
docker build -t bookstore-backend:1.0 ./backend
docker build -t bookstore-frontend:1.0 ./frontend
$registry = Read-Host 'Docker Hub username'
docker login
docker tag bookstore-backend:1.0 "$registry/bookstore-backend:1.0"
docker tag bookstore-frontend:1.0 "$registry/bookstore-frontend:1.0"
docker push "$registry/bookstore-backend:1.0"
docker push "$registry/bookstore-frontend:1.0"
```

Registry links: https://hub.docker.com/r/<username>/bookstore-backend and https://hub.docker.com/r/<username>/bookstore-frontend.

## Deploy

```powershell
kubectl apply -f k8s/00-namespace.yaml
Get-ChildItem k8s/0[1-6]*.yaml | ForEach-Object { kubectl apply -f $_.FullName }
kubectl -n bookstore set image deployment/backend backend="$registry/bookstore-backend:1.0"
kubectl -n bookstore set image deployment/frontend frontend="$registry/bookstore-frontend:1.0"
kubectl apply -f monitoring/resources.json
kubectl -n bookstore get pods,svc,pvc
```

For a local cluster sharing Docker images, omit the two set-image commands. Optional: apply k8s/07-ingress.yaml if an nginx ingress controller is installed and k8s/08-hpa.yaml if metrics-server is available.

Local demo credentials in the example Secret are disposable. Replace them for any non-demo installation.

Application: http://localhost:30080 (Docker Desktop NodePort). If unavailable, run the following in separate terminals:

```powershell
kubectl -n bookstore port-forward svc/frontend 8080:80
kubectl -n bookstore port-forward svc/prometheus 9090:9090
kubectl -n bookstore port-forward svc/grafana 3000:3000
kubectl -n bookstore port-forward svc/backend 3001:3000
```

- Application: http://localhost:8080
- Backend metrics: http://localhost:3001/metrics
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000 (admin / bookstore-demo)

Open the application, verify both seeded books appear, and place a demo order. Optional Compose verification: `docker compose up --build -d`, visit http://localhost:8080, then `docker compose down`.

## PromQL

Run in Prometheus at http://localhost:9090/query.

```promql
sum(rate(http_requests_total[5m]))
```

Requests per second across backend routes and statuses over five minutes.

```promql
sum by (status_code) (http_requests_total)
```

Cumulative HTTP requests grouped by status code.

```promql
sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m]))
```

CPU usage in cores across application namespace containers. Wait for at least two scrapes.

## Grafana

The dashboard **Online Bookstore Monitoring** is provisioned automatically. Open http://localhost:3000/d/online-bookstore/online-bookstore-monitoring. To import manually, choose Dashboards → New → Import and upload grafana/dashboard.json. Create a Prometheus data source with UID bookstore-prometheus and URL http://prometheus:9090 first.

The provisioned alert **Bookstore High HTTP 5xx Error Rate** evaluates every 30 seconds and fires when the HTTP 5xx percentage exceeds 5% for two minutes. Error series defaults to zero and traffic below 0.1 requests/sec suppresses the rate. See grafana/alert.json.

Enable the test temporarily and wait for the backend rollout:

```powershell
kubectl -n bookstore set env deployment/backend ENABLE_ALERT_TEST=true
kubectl -n bookstore rollout status deployment/backend
kubectl -n bookstore exec deployment/backend -- node -e "setInterval(async()=>{await fetch('http://127.0.0.1:3000/__alert-test');await fetch('http://127.0.0.1:3000/__alert-test?error=true')},250)"
```

The test route responds only to pod-local loopback requests and is disabled by default. Observe Normal → Pending → Alerting in Grafana Alerting → Alert rules. Stop the generator with Ctrl+C, then disable with `kubectl -n bookstore set env deployment/backend ENABLE_ALERT_TEST=false`. Wait for Normal.

## Troubleshooting

- `kubectl get nodes`: ensure Docker Desktop Kubernetes is enabled and context selected.
- `kubectl -n bookstore describe pod <pod>`: inspect image pull, readiness and scheduling failures.
- `kubectl -n bookstore logs deployment/backend`: inspect database connectivity.
- `kubectl get storageclass`: ensure a default dynamic provisioner.
- Prometheus Targets: http://localhost:9090/targets. If CPU data is absent check kubelet proxy RBAC and target errors.
- `kubectl -n bookstore logs deployment/grafana`: inspect provisioning errors.
- `kubectl -n bookstore get events --sort-by=.lastTimestamp`: inspect cluster events.

## Cleanup

```powershell
kubectl delete namespace bookstore
kubectl delete clusterrole bookstore-monitor
kubectl delete clusterrolebinding bookstore-monitor
```

Deleting the namespace removes its PVC and may delete stored demo data. See QUESTION_PAPER.md, SCREENSHOT_GUIDE.md and SUBMISSION_CHECKLIST.md.
