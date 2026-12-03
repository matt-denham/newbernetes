# Episode 12: ConfigMaps and Secrets

Two files which demonstrate how to use configmaps and secrets to keep settings and passwords out of your container image.

- `config.yaml` creates the `config-demo` namespace, a ConfigMap called `web-config` (a log level and a greeting) and a Secret called `db-login` (a username and a fake password)
- `app.yaml` runs a tiny busybox Deployment called `web` that reads both as environment variables, and the ConfigMap again as files under `/config`

▶ Watch the series: https://youtube.com/playlist?list=PLTVdODaaOJ90

## Try it yourself

Create the settings, and see how easily the Secret decodes:

```bash
kubectl apply -f config.yaml
kubectl get configmap,secret -n config-demo
kubectl get secret db-login -n config-demo -o jsonpath='{.data.DB_PASSWORD}' | base64 -d
```

Start the app and read the settings both ways:

```bash
kubectl apply -f app.yaml
kubectl exec -n config-demo deploy/web -- printenv GREETING
kubectl exec -n config-demo deploy/web -- cat /config/GREETING
```

Change the greeting, apply it again, and compare. The file updates on its own (give it a minute or two), but the environment variable keeps the old value until the pod restarts:

```bash
sed -i 's/Hello from episode 12/Hello again/' config.yaml
kubectl apply -f config.yaml
kubectl exec -n config-demo deploy/web -- cat /config/GREETING
kubectl exec -n config-demo deploy/web -- printenv GREETING
kubectl rollout restart deployment web -n config-demo
kubectl exec -n config-demo deploy/web -- printenv GREETING
```

## Notes

- The password in `config.yaml` is fake on purpose. Don't commit a Secret with real values to Git.
- Base64 is encoding, not encryption. On K3s, start the server with `--secrets-encryption` to encrypt Secrets where the cluster stores them.
- Cleaning up removes the namespace and everything in it:

```bash
kubectl delete -f app.yaml
kubectl delete -f config.yaml
```
