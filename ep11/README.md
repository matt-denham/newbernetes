# Episode 11: StatefulSets

`statefulset.yaml` runs three numbered pods (`notes-0`, `notes-1` and `notes-2`), each with its own PersistentVolumeClaim, plus a headless Service that gives every pod its own DNS name. Each time a pod starts, it writes the time and its own name into a file on its own volume, so you can see which disk belongs to which pod.

▶ Watch the series: https://youtube.com/playlist?list=PLTVdODaaOJ90

## Try it yourself

In a second terminal, watch the pods start one at a time, in order:

```bash
kubectl get pods -n sts-demo -w
```

Then apply the file and look at the claims (one per pod):

```bash
kubectl apply -f statefulset.yaml
kubectl get pvc -n sts-demo
```

Delete a pod, and it comes back with the same name and the same data:

```bash
kubectl delete pod -n sts-demo notes-1
kubectl exec -n sts-demo notes-1 -- cat /data/log.txt
```

Look up one pod by name through the headless Service:

```bash
kubectl exec -n sts-demo notes-0 -- nslookup notes-2.notes.sts-demo.svc.cluster.local
```

Scale down and back up. The claims stay, so each pod gets its old data back:

```bash
kubectl scale statefulset notes -n sts-demo --replicas=1
kubectl get pvc -n sts-demo
kubectl scale statefulset notes -n sts-demo --replicas=3
kubectl exec -n sts-demo notes-1 -- cat /data/log.txt
```

## Notes

- Built for K3s, which includes the `local-path` StorageClass. On another distribution, change `storageClassName` to a class your cluster has (`kubectl get storageclass` lists them).
- Deleting only the StatefulSet leaves its claims (and data) behind. Deleting the whole file removes the namespace, which removes the claims too:

```bash
kubectl delete -f statefulset.yaml
```
