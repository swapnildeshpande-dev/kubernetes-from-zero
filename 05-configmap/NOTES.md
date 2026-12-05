# ConfigMap

Non-secret settings (environment names, log levels, whole config files) kept outside the image.
Same shape as a Secret but with `data:` in plain text and no `spec:`.

## Values are strings

```yaml
MAX_CONN: 100      # fails: cannot unmarshal number into ... of type string
MAX_CONN: "100"    # works
```

## Three ways to use it

| Need | Use |
|------|-----|
| One key, maybe renamed | `env` → `valueFrom` → `configMapKeyRef` (`name` + `key`) |
| All keys | `envFrom` → `configMapRef` |
| As files | `volumes` → `configMap` + `volumeMounts` |

## volumes vs volumeMounts

- `volumes:` sits at Pod level, in the same column as `containers:`. It says **what** (which ConfigMap).
- `volumeMounts:` sits inside the container. It says **where** (`mountPath`).
- They are joined by `name`, which must match exactly.
- `items` picks only some keys and names the files.

Mounting over a folder **hides everything that was in it**. To drop one file into an existing
folder use `subPath`:

```yaml
volumeMounts:
  - name: nginx-vol
    mountPath: /etc/nginx/conf.d/default.conf
    subPath: default.conf
```

## What happens when the ConfigMap changes

| Used as | Updates in a running Pod? |
|---------|---------------------------|
| `env` / `envFrom` | No, only after a restart |
| Volume (folder) | Yes, after about a minute |
| Volume with `subPath` | No, never |

The app may still need a reload. In practice: `kubectl rollout restart deployment/<name>`.

## ConfigMap or Secret?

Passwords, tokens and keys go in a Secret. Everything else goes in a ConfigMap.

## Commands

```bash
kubectl create configmap app-config --from-literal=LOG_LEVEL=info --from-file=nginx.conf
kubectl get cm app-config -o yaml
kubectl exec web-vol -- ls /etc/app
kubectl exec web-vol -- cat /etc/logging/level.conf
```
