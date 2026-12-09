# ResourceQuota and LimitRange

| | ResourceQuota | LimitRange |
|---|---|---|
| Applies to | The whole namespace, in total | Each container (or Pod) on its own |
| Answers | "How much may everyone here use together?" | "How much may one container use, and what if it says nothing?" |
| Example | dev gets 4 CPU and 10 Pods in total | Each container defaults to 200m and may not exceed 1 CPU |

Both are enforced by **admission controllers** inside the API server, before anything is saved:

```
kubectl apply → authentication → authorization (RBAC) → admission → etcd
```

- **LimitRanger** is *mutating*: it writes the default requests and limits into the Pod.
- **ResourceQuota** is *validating*: it rejects a Pod that would go over the budget.

## What I saw on my cluster

1. Quota with `requests.cpu`, Pod with no `resources` →
   `Forbidden: failed quota: lab-quota: must specify limits.cpu ... requests.memory`
2. Added the LimitRange, same Pod again → created. `kubectl get pod -o yaml` showed
   `requests: 200m/256Mi` and `limits: 500m/512Mi` that I never wrote.
3. `kubectl describe quota` → the **Used** column is the sum over all Pods
   (10m + 200m = 210m).
4. Fourth Pod with `pods: "3"` →
   `Forbidden: exceeded quota: lab-quota, requested: pods=1, used: pods=3, limited: pods=3`

| Error word | Meaning | Fix |
|------------|---------|-----|
| `must specify` | Resources missing on the Pod | Set them, or add a LimitRange |
| `exceeded quota` | Budget used up | Delete something or raise the quota |

## Choosing the numbers

Measure first (`kubectl top pod`, needs metrics-server), then:

- **requests** ≈ normal usage. The scheduler uses requests to place Pods.
- **CPU limit** ≈ peak + headroom. Going over only throttles (slower).
- **Memory limit** ≈ peak + 20-30%. Going over kills the container (**OOMKilled**).
- **Quota** ≈ the team's requests added up + 20-30%, never more than the nodes have.

`kubectl describe node <node> | grep -A8 "Allocated resources"` shows how much of a node is
already booked. Limits above 100% there mean the node is overcommitted.

## Commands

```bash
kubectl create quota lab-quota -n quota-lab \
  --hard=pods=3,requests.cpu=1,requests.memory=1Gi,limits.cpu=2,limits.memory=2Gi \
  --dry-run=client -o yaml
kubectl describe quota -n quota-lab
kubectl describe limitrange -n quota-lab
kubectl top node        # needs metrics-server
```
