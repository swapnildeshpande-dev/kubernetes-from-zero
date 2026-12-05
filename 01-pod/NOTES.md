# Pod

A Pod is the smallest thing Kubernetes runs. It wraps one or more containers and gets its own IP.

## The 4 questions every manifest answers

| Question | Field |
|----------|-------|
| Which version? | `apiVersion: v1` |
| What kind? | `kind: Pod` |
| What name? | `metadata.name` |
| What runs inside? | `spec.containers` |

## Indentation rules that saved me

1. `apiVersion`, `kind`, `metadata`, `spec` start at column 0.
2. Use 2 spaces per level. Never tabs (`set expandtab tabstop=2 shiftwidth=2` in `~/.vimrc`).
3. Plural names (`containers`, `ports`, `env`, `volumes`) are lists, so each item starts with `- `.
4. Everything that belongs to one container (`name`, `image`, `resources`, `ports`) sits in the
   same column as `name`.
5. `labels` lives inside `metadata`, and each label is a `key: value` pair, one level deeper.

## Resources

```yaml
resources:
  requests:        # what the scheduler reserves
    cpu: 100m      # 100 millicores = 0.1 CPU
    memory: 128Mi  # capital M, small i
  limits:          # hard ceiling; going over memory gets the container OOMKilled
    cpu: 300m
    memory: 256Mi
```

## Commands

```bash
kubectl apply -f pod.yaml
kubectl get pods --show-labels
kubectl get pods -l app=web          # filter by label (-l = selector)
kubectl get pods -L app,env          # show labels as columns (no filtering)
kubectl describe pod web
kubectl explain pod.spec.containers  # field reference, also allowed in the CKA exam
```

## Vim tricks for fixing indentation

```
:9,17>     shift lines 9-17 right by one level
:9,17<     shift left
```
