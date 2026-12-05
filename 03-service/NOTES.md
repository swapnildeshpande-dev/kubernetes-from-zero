# Service

Pod IPs change every time a Pod is replaced. A Service gives a set of Pods one stable IP and DNS
name, load-balances across them and only sends traffic to Pods that are Ready.

## Services find Pods by label only

Not by name, IP or Deployment. Pods created by a Deployment, by hand or by a StatefulSet are all
picked up if their labels match.

```yaml
spec:
  selector:
    app: web       # Service: plain selector. Deployment: selector.matchLabels
```

## Ports

```
Client -> NodeIP:30080 -> Service:80 -> Pod:80
          (nodePort)      (port)        (targetPort = containerPort)
```

## Types

| Type | Reachable from |
|------|----------------|
| ClusterIP (default) | inside the cluster only |
| NodePort | `<any-node-IP>:30000-32767` |
| LoadBalancer | a cloud load balancer (on EKS, an AWS ELB/NLB) |

Switching a Service from ClusterIP to NodePort keeps the same ClusterIP.

## Troubleshooting a Service (most common exam task)

```bash
kubectl get endpoints web-svc        # <none> = label mismatch, 90% of the time
kubectl describe svc web-svc | grep Selector
kubectl get pods --show-labels
kubectl run test --image=busybox -it --rm -- wget -qO- web-svc
```

## Note on node IPs

NodePort opens on every node's IP. On a lab where nodes have private IPs (10.0.0.x), only machines
on that network can reach them; use the VM host, `kubectl port-forward --address 0.0.0.0`, or a
bridged network to reach it from other devices.
