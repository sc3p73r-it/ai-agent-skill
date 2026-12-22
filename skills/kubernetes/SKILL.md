---
name: kubernetes
description: Use when deploying, configuring, or troubleshooting Kubernetes workloads, including Deployments/StatefulSets, Services/Ingress, probes, resource requests and limits, ConfigMaps/Secrets, RBAC, HPA/PDB, Helm/Kustomize, and kubectl debugging.
---

# Kubernetes

## When to use

- Writing or reviewing workload manifests (Deployment, StatefulSet, DaemonSet, Job, CronJob)
- Debugging pods stuck in Pending, CrashLoopBackOff, ImagePullBackOff, OOMKilled, or Evicted
- Configuring Services, Ingress/Gateway, NetworkPolicies, DNS, or storage (PV/PVC)
- Setting up probes, resource requests/limits, HPA, PDB, or autoscaling
- Working with namespaces, RBAC, ServiceAccounts, or Helm/Kustomize overlays
- Investigating node, scheduler, or networking issues

## Concept map

| Object | Role |
| --- | --- |
| Pod | Smallest deployable unit; one or more containers sharing network/storage |
| Deployment → ReplicaSet → Pods | Stateless workloads, rolling updates, rollback |
| StatefulSet | Stable identity + per-pod PVCs for stateful services |
| DaemonSet | One pod per node (agents, CNI, log collectors) |
| Job / CronJob | Run-to-completion and scheduled tasks |
| Service | Stable virtual IP/DNS for a label-selected set of pods (`ClusterIP`, `NodePort`, `LoadBalancer`, `ExternalName`) |
| Ingress / Gateway API | L7 HTTP(S) routing to Services |
| ConfigMap / Secret | Non-sensitive and sensitive config injected as env or volumes |
| PVC / StorageClass | Persistent storage request bound to a PV via a provisioner |
| Namespace / ResourceQuota / LimitRange | Tenancy and resource boundaries |
| RBAC | Role/ClusterRole bound to users/groups/ServiceAccounts via RoleBindings |
| HPA / PDB | Horizontal scaling from metrics and voluntary-disruption protection |

## Default workflow

1. **Confirm context**: `kubectl config current-context`, namespace (`kubectl config view --minify --output 'jsonpath={..namespace}'`), and `kubectl get nodes`. Never apply to the wrong cluster/namespace.
2. **Inspect before editing**: `kubectl get`, `kubectl describe`, events, logs, and the current manifest (`kubectl get <res> -o yaml`). Prefer Git/IaC for lasting changes.
3. **Preview changes**: `kubectl diff -f file.yaml` and/or `kubectl apply --dry-run=server -f file.yaml`.
4. **Apply and watch**: `kubectl apply -f file.yaml`, `kubectl rollout status deployment/<name> -n <ns>`.
5. **Debug with events first**: `kubectl get events -n <ns> --sort-by=.lastTimestamp`, then `describe pod`, then `logs --previous`.
6. **Rollback**: `kubectl rollout undo deployment/<name>` for quick recovery; fix Git if GitOps-managed.

## Guardrails

- **Always verify the context and namespace** before any write/delete; `kubectl delete` with the wrong context is a classic outage.
- **Don't hand-edit live resources** as a habit — controllers and GitOps (Argo CD/Flux) will revert or fight you. Break-glass edits must be back-ported to Git.
- **Set resource requests and limits** on every container; missing requests break scheduling and HPA. Know QoS classes (Guaranteed > Burstable > BestEffort).
- **Probes**: readiness gates traffic; liveness restarts hung processes. Don't make liveness too aggressive or depend on slow downstreams (cascading restarts).
- **Never store secrets in ConfigMaps or plain manifests.** Use External Secrets/Sealed Secrets/SOPS or a secret manager.
- **`kubectl delete pod` is not a fix**; understand why it failed. Avoid `--force --grace-period=0` unless a pod is truly stuck and you accept possible duplicate/lost state.
- **PDBs** protect availability during drains/upgrades; `kubectl drain` respects them.
- **Avoid `:latest`** image tags; use immutable tags/digests.
- Prefer `kubectl auth can-i --as=system:serviceaccount:<ns>:<sa>` to check permissions instead of guessing.
- Watch out for `kubectl exec` in production: read-only investigation first; mutations need care and a record.

## References

- `references/kubectl-cheatsheet.md` — context, inspect, logs, exec, apply, rollout, auth, debug commands
- `references/workloads-and-config.md` — workload specs, probes, resources, ConfigMaps/Secrets, HPA/PDB
- `references/networking-storage-rbac.md` — Services, Ingress, NetworkPolicy, DNS, storage, RBAC
- `references/troubleshooting.md` — failure signatures by pod status, scheduler/networking issues, debugging flow
