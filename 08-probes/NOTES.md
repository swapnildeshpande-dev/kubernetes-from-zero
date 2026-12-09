# Probes

The kubelet on each node runs these checks on a schedule.

| Probe | Question | When it fails |
|-------|----------|---------------|
| **liveness** | Is the app alive, or hung? | The **container is restarted** (same Pod, same node) |
| **readiness** | Can it take traffic right now? | Removed from the Service endpoints. **No restart.** Runs all the time, not only at start |
| **startup** | Has a slow app finished starting? | Liveness and readiness wait until it passes. If it never passes, restart |

## How a check passes

| Type | Passes when |
|------|-------------|
| `httpGet` | HTTP status 200-399 |
| `exec` | The command exits 0 |
| `tcpSocket` | The port accepts a connection |
| `grpc` | The gRPC health check says SERVING |

## Timing fields

| Field | Default | Meaning |
|-------|---------|---------|
| `initialDelaySeconds` | 0 | Wait before the first check |
| `periodSeconds` | 10 | How often |
| `timeoutSeconds` | 1 | No answer in time = failure |
| `failureThreshold` | 3 | Failures **in a row** before acting |

Startup time allowed = `failureThreshold × periodSeconds` (e.g. a Java app needing 2 minutes:
`periodSeconds: 10`, `failureThreshold: 12`).

## What I saw on my cluster

**readiness.yaml**
- `Running` but `READY 0/1`; event `Readiness probe failed: HTTP probe failed with statuscode: 404 (x16 over 70s)`
- `kubectl get endpoints web` empty
- After `kubectl exec web -- sh -c 'echo ok > /usr/share/nginx/html/ready.html'`:
  `READY 1/1`, endpoint `10.244.189.97:80`, `RESTARTS 0`

**liveness.yaml**
- Restarted at 25s, 44s, 60s, then `CrashLoopBackOff` with growing waits
  (about 10s, 20s, 40s, 80s, 160s, capped at 5 minutes)
- Every restart is a fresh container, so the file never exists: an endless loop

**startup.yaml**
- No restart for 150s, then one restart when I missed the window
- Created the file inside the next window: `READY 1/1`, `RESTARTS 1`, and it stayed that way

## Lessons

- A liveness probe on a wrong path or port, or one that checks before the app is up, causes a
  restart loop. In troubleshooting: `kubectl describe pod` → `Liveness probe failed`.
- Readiness is what makes rolling updates zero-downtime: old Pods keep serving until new ones
  are ready.
- `v1 Endpoints is deprecated in v1.33+`: newer clusters use
  `kubectl get endpointslices -l kubernetes.io/service-name=web`.
