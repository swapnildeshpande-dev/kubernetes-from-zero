# Deployment

A Pod on its own is fragile: if it dies, it is gone. A Deployment is a manager that keeps the
number of Pods you ask for running at all times.

## The R-S-T trick

```yaml
spec:
  replicas: 3      # R: how many?
  selector: ...    # S: which Pods?
  template: ...    # T: what does each Pod look like?
```

- `replicas`, `selector` and `template` are siblings: same column.
- **The template is a Pod** with `apiVersion` and `kind` removed, indented under `template:`.
- Deployment has **two** `spec` blocks: the outer one (R-S-T) and the Pod's own one inside `template`.
- "What you search for, you must put on": `selector.matchLabels` must match `template.metadata.labels`.

## How it actually works

```
Deployment  ->  ReplicaSet  ->  Pods
(manager)       (one version)   (workers)
```

Changing the template (for example the image) creates a new ReplicaSet and replaces Pods one by one:
a **rolling update**. The old ReplicaSet stays at 0 Pods so you can roll back.

## Experiments worth doing

```bash
kubectl apply -f deployment.yaml
kubectl delete pod <one-pod>                      # a new one appears
kubectl scale deploy web --replicas=5
kubectl set image deploy/web httpd=httpd:2.4.62   # rolling update
kubectl rollout status deploy/web
kubectl get rs                                    # one ReplicaSet per revision
kubectl rollout history deploy web
kubectl rollout undo deploy web --to-revision=1
kubectl annotate deploy web kubernetes.io/change-cause="update image"
```

Change a Pod's label (`kubectl label pod <pod> app=test --overwrite`) and the Deployment
creates a replacement: it only "sees" Pods through the label selector.

## Generate a starting point (exam tip)

```bash
kubectl create deploy web --image=httpd --replicas=3 --dry-run=client -o yaml > deploy.yaml
```
