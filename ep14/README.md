# Episode 14: Jobs and CronJobs

Three small files that show tasks that are meant to finish.

- `job.yaml` creates the `jobs-demo` namespace and a Job called `countdown` that has to succeed 3 times, one pod at a time
- `broken-job.yaml` runs a Job called `broken` that always fails, so you can watch Kubernetes retry it (waiting longer each time) and then give up
- `cronjob.yaml` runs a CronJob called `heartbeat` that creates a new Job every minute

▶ Watch the series: https://youtube.com/playlist?list=PLTVdODaaOJ90

## Try it yourself

Run the Job, and watch the pods finish one after another:

```bash
kubectl apply -f job.yaml
kubectl get pods -n jobs-demo -w
```

In another terminal, check the Job and read its logs:

```bash
kubectl get jobs -n jobs-demo
kubectl logs -n jobs-demo job/countdown
```

Watch a Job fail, retry and give up (it ends with the reason `BackoffLimitExceeded`):

```bash
kubectl apply -f broken-job.yaml
kubectl get jobs -n jobs-demo
kubectl events -n jobs-demo --types=Warning
```

Start the CronJob, then run it right away instead of waiting for the next minute:

```bash
kubectl apply -f cronjob.yaml
kubectl get cronjobs -n jobs-demo
kubectl create job --from=cronjob/heartbeat now -n jobs-demo
kubectl logs -n jobs-demo job/now
```

## Notes

- The CronJob sets `timeZone: "America/Toronto"`. Change it to your own time zone, or leave it out to use the cluster's clock.
- Every minute is far too often for most schedules. Try `"0 2 * * *"` (every night at 2 am) once you're done testing.
- Cleaning up (remove `job.yaml` last, because it holds the namespace):

```bash
kubectl delete -f cronjob.yaml
kubectl delete -f broken-job.yaml
kubectl delete -f job.yaml
```
