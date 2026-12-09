# Kubernetes from Zero

My hands-on path to the **CKA (Certified Kubernetes Administrator)**, written up as I learn it.
Every YAML here is one I wrote by hand on my own kubeadm cluster (1 control plane + 2 workers),
broke and fixed. Each topic also has a short video.

**Author:** Swapnil Deshpande, Senior DevOps Engineer, 10+ years in Linux and AWS

**Channel:** Cloud with Swapnil, on [YouTube](https://youtube.com/@cloudwithswapnil) and [Instagram](https://instagram.com/cloudwithswapnil)

## Topics

| # | Topic | Files | Notes | Video |
|---|-------|-------|-------|-------|
| 1 | Pod | [`01-pod/`](01-pod/) | [Notes](01-pod/NOTES.md) | Part 1 |
| 2 | Deployment | [`02-deployment/`](02-deployment/) | [Notes](02-deployment/NOTES.md) | Part 2 |
| 3 | Service (ClusterIP, NodePort) | [`03-service/`](03-service/) | [Notes](03-service/NOTES.md) | Part 3 |
| 4 | Secret | [`04-secret/`](04-secret/) | [Notes](04-secret/NOTES.md) | Part 4 |
| 5 | ConfigMap | [`05-configmap/`](05-configmap/) | [Notes](05-configmap/NOTES.md) | Part 5 |
| 6 | Namespaces | [`06-namespace/`](06-namespace/) | [Notes](06-namespace/NOTES.md) | planned |
| 7 | ResourceQuota and LimitRange | [`07-quota-limitrange/`](07-quota-limitrange/) | [Notes](07-quota-limitrange/NOTES.md) | Part 6 (coming) |
| 8 | Probes (liveness, readiness, startup) | [`08-probes/`](08-probes/) | [Notes](08-probes/NOTES.md) | planned |
| 9 | Deployment strategies | — | — | planned |
| 10 | Scheduling (nodeSelector, affinity, taints) | — | — | planned |
| 11 | Volumes (PV, PVC, StorageClass) | — | — | planned |
| 12 | Jobs, CronJobs, DaemonSets, StatefulSets | — | — | planned |
| 13 | Networking (DNS, Ingress, Gateway API, NetworkPolicy) | — | — | planned |
| 14 | RBAC and admission controllers | — | — | planned |
| 15 | Cluster admin and troubleshooting | — | — | planned |

## Templates

[`templates/`](templates/) has a commented template for every common resource (Pod to HPA),
each starting with the `kubectl ... --dry-run=client -o yaml` command that generates it.

## The most useful page here

**[`mistakes-log.md`](mistakes-log.md)** lists every real error I hit while learning: the exact
message, what caused it and the fix. If your YAML fails, search that page for your error text.

## Try it

```bash
kubectl apply -f 01-pod/pod.yaml
kubectl apply -f 02-deployment/deployment.yaml
kubectl apply -f 03-service/service-nodeport.yaml
curl http://<any-node-ip>:30080      # "It works!"
```

Check a file without creating anything:

```bash
kubectl apply -f 02-deployment/deployment.yaml --dry-run=server
```

## CI

Every push runs a GitHub Actions workflow, [`.github/workflows/validate.yml`](.github/workflows/validate.yml):

- **yamllint** checks YAML syntax and indentation.
- **kubeconform** checks every manifest against the Kubernetes API schemas, so a typo like
  `containersPort` or `matchlabels` fails the pipeline before it reaches a cluster.

## Repo layout

```
01-pod/            Pod manifest + notes
02-deployment/     Deployment manifest + notes
03-service/        ClusterIP and NodePort Services + notes
04-secret/         Secret (dummy values) and how a Pod reads it
05-configmap/      ConfigMap as env variables and as files
06-namespace/      dev and prod with the same names, DNS across namespaces
07-quota-limitrange/  Namespace budget and per-container defaults
08-probes/         Liveness, readiness and startup probes, with what each did on my cluster
templates/         20 ready-to-copy YAML templates, each with its kubectl generate command
shorts/            Script and on-screen text for every Short
docs/              Content plan and how the videos are made
mistakes-log.md    Every error I hit and how I fixed it
```

## Lab setup

- kubeadm cluster on local VMs (Vagrant + libvirt): `controller`, `worker1`, `worker2`
- Kubernetes v1.34, CRI-O runtime, Calico CNI
