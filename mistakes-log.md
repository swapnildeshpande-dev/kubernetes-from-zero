# Mistakes log

Every error I actually hit while learning, with the message, the cause and the fix.
Search this page for the text of your error.

## YAML parsing errors (`error parsing ... error converting YAML to JSON`)

These come from the YAML itself, before Kubernetes looks at it. Almost always spaces.

| Error | Cause | Fix |
|-------|-------|-----|
| `mapping values are not allowed in this context` | A key indented wrongly or written on the same line as its parent, e.g. `metadata: name: mypod` | Put the child on its own line, 2 spaces in |
| `did not find expected key` | Siblings not in the same column (`requests:` at 9 spaces, `limits:` at 8) | Line up siblings exactly |
| `did not find expected '-' indicator` | A key (`ports:`) one space left of its siblings, so YAML expects a new list item | Put it in the same column as `name` / `image` |

## Kubernetes schema errors (`Error from server (BadRequest)`)

The YAML parsed, but the fields are wrong. The error names the field path.

| Error | Cause | Fix |
|-------|-------|-----|
| `cannot unmarshal string into ... containers of type v1.Container` | Missing colon: `- name nginx` | `- name: nginx` (colon and a space) |
| `unknown field "spec.conatiners"` | Typo | `containers` |
| `unknown field "spec.ports"` | `ports` written under `spec` instead of inside the container | Indent it to the `name` column |
| `unknown field "metadata.env"` | Label written next to `labels:` instead of under it | `labels:` then `env: prod` 2 spaces in |
| `unknown field "spec.selector.matchlabels"` | Wrong case | `matchLabels` (fields are camelCase) |
| `unknown field "...ports[0].containersPort"` | Extra `s` | `containerPort` (only lists are plural) |
| `unknown field "spec.template.metdata"` / `images` | Typos | `metadata`, `image` |
| `no matches for kind "Deployment" in version "app/v1"` | Wrong API group | `apiVersion: apps/v1` |
| `Pod "x" is invalid ... kind: pod` style failures | `kind` is case-sensitive | `kind: Pod` |
| `metadata: nginxapp` rejected | `metadata` is a map, not a value | `metadata:` then `name: nginxapp` |
| `targetPort` empty / null | Key left without a value | `targetPort: 80` |
| `nodePort: Forbidden: may not be used when type is 'ClusterIP'` | `nodePort` set but `type` missing | Add `type: NodePort` |
| `nodePort ... provided port is not in the valid range` | `nodePort: 8080` | Use 30000-32767, e.g. `30080` |
| `spec.type: Unsupported value: "nodePort"` | Value case | `type: NodePort`. Keys are camelCase (`nodePort`), type values are PascalCase (`NodePort`) |
| `cannot unmarshal number into Go struct field ConfigMap.data of type string` | `MAX_CONN: 100` in a ConfigMap | Quote it: `MAX_CONN: "100"` (same for `true`, `yes`, ports) |
| `unknown field "...env[0].valueFrom.SecretKeyRef"` | Capital S | `secretKeyRef` |
| `unknown field "spec.containers[0].iamge"` | Typo | `image` (catch these with `kubectl apply --dry-run=client`) |
| Pod stuck in `ContainerCreating`, event `configmap "app-config" not found` | ConfigMap not created yet, or wrong name in the volume | `kubectl get cm`, then match the name |
| `failed quota: lab-quota: must specify limits.cpu ... requests.memory` | Namespace has a ResourceQuota on cpu/memory, Pod has no `resources` | Add `resources`, or a LimitRange that fills in defaults |
| `exceeded quota: lab-quota, requested: pods=1, used: pods=3, limited: pods=3` | Quota budget used up | Delete a Pod or raise the quota |
| `unknown field "spec.selectors"` | Plural typo in a Deployment | `selector` |
| `unknown field "spec.template.spec.containers[0].resoruces"` | Typo | `resources` |
| `Service ... unknown field "ports", "selectors", "type"` | Fields written at the top level of a Service | Put them under `spec:` (and `selector`, not `selectors`) |
| Pod `CrashLoopBackOff`, event `Liveness probe failed: ... 404` | Liveness checks a path that does not exist | Fix the path/port, or give a slow app a `startupProbe` |
| nginx Pod never serves, exits after 30s | Copied a busybox example with `args: [/bin/sh, -c, ...]` onto nginx, replacing its command | Copy examples that match the image; no `args` for nginx |
| `error: Metrics API not available` | metrics-server not installed | Install it (lab: add `--kubelet-insecure-tls`) |

## The silent one (no error at all)

`resources:` written under the Pod `spec` instead of inside the container was **accepted**:
newer Kubernetes versions have a Pod-level `spec.resources` field. The limits applied to the
whole Pod, not the container. Lesson: no error does not mean correct. Always check with
`kubectl describe pod`.

## kubectl gotchas

| Command | Problem | Fix |
|---------|---------|-----|
| `kubectl get pods -l app, dev` | Space after the comma: `dev` is read as a Pod name | `-l app,dev` |
| `kubectl get pods -L prod` | `-L` takes label **keys**, not values | `-L env` |
| `vim file.yaml cat file.yaml` | Opened 3 files in vim, including one called `cat` | Run the commands separately |

## Patterns I keep repeating

- **Plural keys.** `pods`, `limits`, `requests`, `containers`, `volumes`, `ports`. I wrote `pod`,
  `limit.cpu`, `request.cpu`, `selectors`; `kubectl apply --dry-run=server` catches all of them.
- **Wrong level.** `spec:` of a Pod template must sit inside `template:`; Service fields sit under `spec:`.

## Habits that prevent most of these

1. Every `:` and `-` is followed by a space.
2. Siblings share a column; children are 2 spaces further in.
3. Run `kubectl apply -f x.yaml --dry-run=server` before applying. It catches typos and unknown fields.
4. `kubectl explain <kind>.<field>` instead of guessing field names.
