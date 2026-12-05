# YAML templates

Copy a file, change the lines marked `CHANGE`, apply. Each file starts with the `kubectl`
command that generates it, so in the exam you type the command instead of the YAML.

## One-time setup

```bash
echo 'alias k=kubectl' >> ~/.bashrc
echo 'export do="--dry-run=client -o yaml"' >> ~/.bashrc
source ~/.bashrc
```

Then: `k create deploy web --image=nginx $do > deploy.yaml`

## Rule

- The skeleton (`apiVersion`, `kind`, `metadata`): always generated, never typed.
- The parts kubectl cannot generate (volumes, env, probes, affinity): copy from here or check
  `k explain pod.spec.<field>`.
- Before applying: `k apply -f file.yaml --dry-run=server`.

| File | What |
|------|------|
| 01-pod.yaml | Pod with resources |
| 02-deployment.yaml | Deployment (R-S-T) |
| 03-service-clusterip.yaml | ClusterIP Service (T-S-P) |
| 04-service-nodeport.yaml | NodePort Service |
| 05-configmap.yaml | ConfigMap with values and a file |
| 06-secret.yaml | Secret (dummy values) |
| 07-pod-env-from-configmap-secret.yaml | env, envFrom, configMapKeyRef, secretKeyRef |
| 08-pod-volume-configmap-secret.yaml | ConfigMap and Secret as files, items, subPath |
| 09-pod-probes.yaml | readiness and liveness probes |
| 10-namespace.yaml | Namespace |
| 11-pv-pvc-pod.yaml | PV, PVC and a Pod using it |
| 12-pod-emptydir-sidecar.yaml | two containers sharing emptyDir |
| 13-job-cronjob.yaml | Job and CronJob |
| 14-daemonset.yaml | DaemonSet with a control-plane toleration |
| 15-statefulset.yaml | headless Service + StatefulSet with volumeClaimTemplates |
| 16-scheduling.yaml | nodeSelector, tolerations, node affinity |
| 17-ingress.yaml | Ingress |
| 18-networkpolicy.yaml | NetworkPolicy |
| 19-rbac.yaml | ServiceAccount, Role, RoleBinding |
| 20-hpa.yaml | HorizontalPodAutoscaler |
