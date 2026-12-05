# Secret

A Secret holds small sensitive values (passwords, tokens, keys) apart from the Pod spec, so the
same image and YAML work in every environment.

## base64 is not encryption

```bash
kubectl get secret mysql-secret -o jsonpath='{.data.MYSQL_PASSWORD}' | base64 -d
```

Anyone who can read the Secret can read the password. Real protection comes from:

- **RBAC**: only the app's ServiceAccount may `get` the Secret
- **Encryption at rest** for etcd (`EncryptionConfiguration`, or KMS on EKS)
- **An external store**: on EKS, the External Secrets Operator syncing from AWS Secrets Manager

## `data` vs `stringData`

| Field | You write | Stored as |
|-------|-----------|-----------|
| `data` | base64 yourself (`echo -n 'pass' \| base64`) | base64 |
| `stringData` | plain text | converted to base64 for you |

`echo -n` matters: without `-n` a newline ends up inside the password.

## Reading it in a Pod

| Need | Use |
|------|-----|
| One key, maybe renamed | `env` → `valueFrom` → `secretKeyRef` (`name` + `key`) |
| All keys as they are | `envFrom` → `secretRef` |
| As files (certs, keys) | volume `secret:` → `secretName:` (not `name:`) |

For passwords prefer `env` + `secretKeyRef`: the container gets only the keys it needs.

## Types I used

| Type | For | Create with |
|------|-----|-------------|
| `Opaque` | anything (default) | `kubectl create secret generic` |
| `kubernetes.io/dockerconfigjson` | pulling from a private registry | `kubectl create secret docker-registry` |
| `kubernetes.io/tls` | TLS cert + key (Ingress) | `kubectl create secret tls --cert --key` |

## Commands

```bash
kubectl create secret generic mysql-secret --from-literal=MYSQL_PASSWORD='...'
kubectl get secrets
kubectl describe secret mysql-secret          # shows keys and sizes, not values
kubectl exec secret-demo -- env | grep DB_
```
