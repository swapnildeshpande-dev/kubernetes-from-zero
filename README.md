# Kubernetes from Zero

My hands-on path to the **CKA (Certified Kubernetes Administrator)**, written up as I learn it.
Every YAML here is one I wrote by hand on my own kubeadm cluster (1 control plane + 2 workers),
broke and fixed. Each topic also has a short video.

**Author:** Swapnil Deshpande, Senior DevOps Engineer, 9+ years in AWS and Linux
**Channel:** Cloud with Swapnil, on [YouTube](https://youtube.com/@cloudwithswapnil) and [Instagram](https://instagram.com/cloudwithswapnil)

## Topics

| # | Topic | Files | Notes | Video |
|---|-------|-------|-------|-------|
| 1 | Pod | [`01-pod/`](01-pod/) | [Notes](01-pod/NOTES.md) | Part 1 |
| 2 | Deployment | [`02-deployment/`](02-deployment/) | [Notes](02-deployment/NOTES.md) | Part 2 |
| 3 | Service (ClusterIP, NodePort) | [`03-service/`](03-service/) | [Notes](03-service/NOTES.md) | Part 3 (coming) |
| 4 | ConfigMap and Secret | — | — | planned |
| 5 | Volumes (PV, PVC) | — | — | planned |
| 6 | Namespaces and RBAC | — | — | planned |
| 7 | Ingress | — | — | planned |
| 8 | Scheduling (nodeSelector, taints, affinity) | — | — | planned |
| 9 | Troubleshooting | — | — | planned |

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

Every push runs [`.gitlab-ci.yml`](.gitlab-ci.yml):

- **yamllint** checks YAML syntax and indentation.
- **kubeconform** checks every manifest against the Kubernetes API schemas, so a typo like
  `containersPort` or `matchlabels` fails the pipeline before it reaches a cluster.

## Repo layout

```
01-pod/            Pod manifest + notes
02-deployment/     Deployment manifest + notes
03-service/        ClusterIP and NodePort Services + notes
shorts/            Script and on-screen text for every Short
docs/              Content plan and how the videos are made
mistakes-log.md    Every error I hit and how I fixed it
```

## Lab setup

- kubeadm cluster on local VMs (Vagrant + libvirt): `controller`, `worker1`, `worker2`
- Kubernetes v1.34, CRI-O runtime, Calico CNI
