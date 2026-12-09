# Namespaces

A namespace is a **logical** boundary inside one cluster: dev, test and prod can each have a
Deployment called `web` without clashing.

## What a namespace separates, and what it does not

| Separated per namespace | Not separated |
|-------------------------|---------------|
| Object names (`web` in dev and in prod) | **Network**: a Pod in dev can reach a Service in prod |
| Access, through RBAC (Role + RoleBinding) | **Nodes**: Pods from every namespace share the same nodes |
| Resource budget, through ResourceQuota and LimitRange | Cluster-wide objects: Node, PersistentVolume, StorageClass, ClusterRole, Namespace itself |

Network isolation needs a **NetworkPolicy** and a CNI that enforces it (Calico does, Flannel does not).

## The namespaces every cluster starts with

| Namespace | What is in it |
|-----------|---------------|
| `default` | Anything created without `-n` |
| `kube-system` | Control plane static Pods (apiserver, etcd, scheduler, controller-manager), CoreDNS, kube-proxy, the CNI |
| `kube-public` | Readable by everyone, used for cluster info |
| `kube-node-lease` | Node heartbeats |

## DNS across namespaces

```
web-svc                          # same namespace
web-svc.prod                     # another namespace
web-svc.prod.svc.cluster.local   # full name
```

A Pod's `/etc/resolv.conf` search list puts its own namespace first, which is why the short
name only works inside the same namespace.

## Commands

```bash
kubectl create ns dev
kubectl get pods -n dev
kubectl get pods -A                                   # all namespaces
kubectl config set-context --current --namespace=dev  # change the default
kubectl config view --minify | grep namespace         # which one am I in?
kubectl api-resources --namespaced=false              # cluster-wide kinds
kubectl delete ns dev                                 # deletes EVERYTHING inside it
```

## Exam habit

Every CKA task starts with a `kubectl config use-context ...` line. Run it, and check the
namespace the task names. Work done in the wrong namespace scores zero.
