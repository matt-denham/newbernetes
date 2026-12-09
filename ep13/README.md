# Episode 13: Health checks and resources

Two small files that show probes and resource limits in action.

- `web.yaml` creates the `health-demo` namespace and an nginx Deployment called `web` with a readiness probe (it looks for `/ready.html`), a liveness probe (it checks the home page), and CPU and memory requests and limits, plus a Service in front of it
- `hungry.yaml` runs a busybox Deployment called `hungry` with a 64 Mi memory limit, which tries to use about 200 MB a few seconds after it starts

▶ Watch the series: https://youtube.com/playlist?list=PLTVdODaaOJ90

## Try it yourself

In a second terminal, watch the pods:

```bash
kubectl get pods -n health-demo -w
```

Start the web app. It shows `Running`, but `0/1` ready, because `/ready.html` doesn't exist yet:

```bash
kubectl apply -f web.yaml
kubectl events -n health-demo --types=Warning
```

Make it ready:

```bash
kubectl exec -n health-demo deploy/web -- sh -c 'echo ok > /usr/share/nginx/html/ready.html'
```

Break the home page, and the liveness probe restarts the container (watch the RESTARTS column):

```bash
kubectl exec -n health-demo deploy/web -- rm /usr/share/nginx/html/index.html
```

See what it actually uses:

```bash
kubectl top pods -n health-demo
```

Start the hungry app, and watch it get `OOMKilled`, then go into `CrashLoopBackOff`:

```bash
kubectl apply -f hungry.yaml
```

## Notes

- `kubectl top` needs metrics-server, which K3s includes. Give it a minute after the pods start.
- A restarted container starts fresh from its image, so after the liveness restart, `/ready.html` is gone again and the pod goes back to not ready.
- Cleaning up removes the namespace and everything in it:

```bash
kubectl delete -f hungry.yaml
kubectl delete -f web.yaml
```
