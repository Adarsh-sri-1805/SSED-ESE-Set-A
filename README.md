# Online Bookstore

React/Vite → Nginx frontend → Express backend → PostgreSQL PVC. Prometheus scrapes the backend, kubelet/cAdvisor and kube-state-metrics. Grafana provisions its data source, dashboard and alert.

## Prerequisites

Docker Desktop with Linux containers, a Kubernetes cluster (Kind or Docker Desktop), kubectl, Git, and a Docker Hub account. Verify with `docker info` and `kubectl get nodes`.

## Build and publish

In PowerShell, from this directory:

```powershell
docker build -t bookstore-backend:1.0 ./backend
docker build -t bookstore-frontend:1.0 ./frontend
$registry = 'adarsh12082142'
docker login
docker tag bookstore-backend:1.0 "$registry/bookstore-backend:1.0"
docker tag bookstore-frontend:1.0 "$registry/bookstore-frontend:1.0"
docker push "$registry/bookstore-backend:1.0"
docker push "$registry/bookstore-frontend:1.0"
```

Registry links: https://hub.docker.com/r/adarsh12082142/bookstore-backend and https://hub.docker.com/r/adarsh12082142/bookstore-frontend.

## Deploy

For this Windows deployment use Kind. To recreate the local cluster from scratch, install Kind and run `kind create cluster --name bookstore --config k8s/kind-config.yaml --kubeconfig .local/kubeconfig` after creating the `.local` directory. If using the existing local Kind cluster, set the kubeconfig in each PowerShell terminal first:

```powershell
$env:KUBECONFIG = (Resolve-Path .local/kubeconfig).Path
kubectl get nodes
```



```powershell
kubectl apply -f k8s/00-namespace.yaml
Get-ChildItem k8s/0[1-6]*.yaml | ForEach-Object { kubectl apply -f $_.FullName }
kubectl apply -f monitoring/resources.json
kubectl -n bookstore get pods,svc,pvc
```

The manifests already reference the published Docker Hub images. Optional: apply k8s/07-ingress.yaml if an nginx ingress controller is installed and k8s/08-hpa.yaml if metrics-server is available.

Local demo credentials in the example Secret are disposable. Replace them for any non-demo installation.

Application: http://localhost:30080 (Kind NodePort). If unavailable, run the following in separate terminals:

```powershell
kubectl -n bookstore port-forward svc/frontend 8082:80
kubectl -n bookstore port-forward svc/prometheus 9090:9090
kubectl -n bookstore port-forward svc/grafana 3000:3000
kubectl -n bookstore port-forward svc/backend 3001:3000
```

- Application: http://localhost:30080 (fallback http://localhost:8082)
- Backend metrics: http://localhost:30080/metrics (or http://localhost:3001/metrics with backend port-forward)
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000 (admin / bookstore-demo)

Open the application, verify both seeded books appear, and place a demo order. Optional Compose verification: `docker compose up --build -d`, visit http://localhost:8081, then `docker compose down`.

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
kubectl -n bookstore exec deployment/backend -- node -e "let n=0; const t=setInterval(async()=>{await fetch('http://127.0.0.1:3000/__alert-test');await fetch('http://127.0.0.1:3000/__alert-test?error=true');n++},250);setTimeout(()=>{clearInterval(t);console.log('Completed pairs: '+n)},240000)"
```

The test route responds only to pod-local loopback requests and is disabled by default. Observe Normal → Pending → Alerting in Grafana Alerting → Alert rules. The generator stops automatically after four minutes. Disable the test when finished (or to stop it earlier) with `kubectl -n bookstore set env deployment/backend ENABLE_ALERT_TEST=false`. Wait up to five minutes for Normal as the rate window expires.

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

## GitHub submission

Fork: https://github.com/Adarsh-sri-1805/SSED-ESE-Set-A

Create the PR from the fork main branch to the instructor main branch: https://github.com/atindeRR/SSED-ESE-Set-A/compare/main...Adarsh-sri-1805:SSED-ESE-Set-A:main?expand=1 . Fill in name and roll number using PULL_REQUEST_TEMPLATE.md and attach screenshots. Submit fork and PR URLs on Moodle.

## Verified deployment results (18 December 2026)

- Kind v0.30.0, Kubernetes v1.34.0, context `kind-bookstore`.
- All six Pods Running and Ready; PostgreSQL 1 GiB PVC Bound.
- Both Docker Hub image tags verified remotely.
- Application homepage HTTP 200, catalogue returned two seeded books, demo order `ORD-1797568617884` accepted through Kubernetes.
- All three Prometheus targets UP (backend, cAdvisor and kube-state-metrics).
- Required PromQL results during controlled traffic: 5.19 requests/s; status 200 = 748 and status 500 = 684; namespace CPU = 0.11258 cores. Measurements vary over time.
- Dashboard CPU panel returned 0.01955 cores and ready backend Pod count returned 1 during verification. Grafana data source and four dashboard panel definitions verified through its API.
- Actual Grafana alert observed Normal at 10:08:35 IST, Pending at 10:09:05 IST and Alerting at 10:11:05 IST, with healthy evaluation. Observed HTTP 5xx percentage during Pending was 45.92%. Rule evaluation interval 30 seconds and pending duration 120 seconds confirmed through Grafana API. The four-minute generator completed 958 request pairs; the test was disabled, returned HTTP 404, and Grafana recovered to Normal at 10:17:30 IST with healthy evaluation.
- Optional Ingress and HPA manifests provided. This cluster has no ingress controller or metrics-server API. NodePort and cAdvisor satisfy application exposure and monitoring requirements.

Screenshots must be captured manually as described in SCREENSHOT_GUIDE.md.