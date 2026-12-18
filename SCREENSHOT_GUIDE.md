# Screenshot sequence

Run each command from the project directory. In each terminal using the local Kind cluster, first run `$env:KUBECONFIG = (Resolve-Path .local/kubeconfig).Path`. Capture the real output after deployment. Save images in an evidence folder.

1. Docker image build/tag evidence: `docker images`; show both application images. Open both Docker Hub repository pages showing tag 1.0 after push.
2. Kubernetes pods: `kubectl get pods -n bookstore -o wide` showing Running and Ready.
3. Kubernetes Services: `kubectl get svc -n bookstore` showing frontend NodePort and internal Services.
4. Storage: `kubectl get pvc -n bookstore` showing Bound.
5. Configuration: `kubectl get configmap,secret -n bookstore` showing resource names. Avoid displaying secret values.
6. Probes and resources: `kubectl describe deployment backend -n bookstore`; capture requests, limits and probes.
7. Open http://localhost:30080 and capture the catalogue.
8. Click Place demo order on a book and capture the successful message.
9. Open http://localhost:30080/metrics and capture HTTP counters and process metrics.
10. Start `kubectl -n bookstore port-forward svc/prometheus 9090:9090`; open http://localhost:9090/targets and capture backend UP and other scrape jobs.
11. At http://localhost:9090/query execute and capture each query separately:
    - `sum(rate(http_requests_total[5m]))`
    - `sum by (status_code) (http_requests_total)`
    - `sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m]))`
12. Start `kubectl -n bookstore port-forward svc/grafana 3000:3000`; sign in admin / bookstore-demo. Capture the Prometheus data source.
13. Open http://localhost:3000/d/online-bookstore/online-bookstore-monitoring; capture all four dashboard panels with data.
14. Open Grafana Alerting → Alert rules → Bookstore High HTTP 5xx Error Rate. Capture condition, evaluation interval and pending period.
15. Run the controlled generator in README. Capture Pending and Alerting states in Grafana. Allow the four-minute generator to finish, disable the test, wait for Normal and capture recovery.
16. Capture the GitHub fork and PR pages after pushing and creating the PR.
