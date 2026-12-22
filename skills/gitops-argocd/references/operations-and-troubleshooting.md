# Operations and Troubleshooting

## Daily commands

```bash
argocd app list
argocd app get payments-prod          # sync status, health, conditions, resources, history
argocd app get payments-prod --refresh   # force git/API refresh (otherwise polled/cached)
argocd app diff payments-prod         # desired vs live
argocd app manifests payments-prod    # rendered manifests Argo CD will apply
argocd app sync payments-prod         # manual sync (use --dry-run / --prune / --resource if needed)
argocd app wait payments-prod --sync --health   # block until Synced/Healthy (timeout adjustable)
argocd app history payments-prod
argocd app rollback payments-prod <id>  # cluster state rollback; does NOT change Git
argocd app resources payments-prod
argocd app logs payments-prod           # pod logs for the app's resources
```

`kubectl -n argocd get applications`, `kubectl -n argocd describe app <name>`, and `kubectl -n argocd get app <name> -o jsonpath='{.status.conditions}'` are useful when the CLI isn't available.

## Status meanings

| Status | Meaning / next check |
| --- | --- |
| Synced / Healthy | Live matches desired and workloads are healthy |
| OutOfSync | Diff exists (Git changed, or drift with selfHeal off, or `ignoreDifferences` needed). `argocd app diff` |
| Synced / Progressing | Applying now — wait or check events |
| Synced / Degraded | Resources exist but health checks fail (pod CrashLoop, deployment unavailable, Job failed) — check workloads, not Argo CD |
| Unknown | Health assessment failed or resource not yet observed |
| Missing | Desired resource not found live (creation blocked by RBAC/admission/quota, or pruned) |

`status.conditions` messages often name the exact failure (e.g. `ComparisonError`, `InvalidSpecError`, `SharedResourceWarning`, webhook/repo errors).

## Failure signatures

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `ComparisonError` / `rpc error: code = Unknown` fetching repo | Bad repo URL/creds, unreachable network, SSH host key not recorded, branch/path missing | Check repo Secret, `argocd repo get <url>`, repo-server logs, known_hosts |
| `InvalidSpecError` | Malformed Application/project/path/chart, missing `targetRevision` | Validate YAML; inspect `argocd app get` conditions |
| `OutOfSync` only for fields you don't control | Controller/webhook defaults or cloud-managed fields (HPA replicas, Service clusterIP, EKS/ALB mutations) | Scope `ignoreDifferences` to exact fields; or `RespectIgnoreDifferences=true` |
| Sync fails on namespace/resource: `forbidden` | AppProject doesn't allow destination/kind, or Argo CD's RBAC lacks permission | Update `AppProject` destinations/resource whitelists; check `argocd-rbac-cm` |
| `SharedResourceWarning` | Two Applications manage the same resource (duplicate ownership) | Remove one owner; adjust paths/instances; avoid overlapping roots |
| Resource stuck `Synced` but not applying | Sync windows denying the project, or manual sync needed, or `PruneLast`/wave waiting on a stuck earlier resource | Check `syncWindows`, sync policy, earlier wave resources/hooks |
| Prune didn't delete / deleted too much | Resource tracking label/annotation changed, or `prune: true` with removed manifests | Inspect labels `argocd.argoproj.io/instance`; review Git diff before merge; restore via Git revert |
| Application deleting hangs | Finalizer waiting on resources that won't delete (PVC/namespace stuck, CRDs finalizers) | Fix underlying resources; `kubectl patch app ...` removing finalizer only as deliberate last resort |
| Hook/Job runs every sync or never cleans up | No `hook-delete-policy`; Job name collision; immutable Job | Add `BeforeHookCreation` / `HookSucceeded`; use unique names via generateName? (use deterministic names with delete policy) |
| `Failed to load target state` / Helm template error | Bad values, missing value file, chart version unavailable | Reproduce locally `helm template` / `kubectl kustomize` on the same path |

## Sync windows and RBAC

- `AppProject.spec.syncWindows` control when syncs/prunes are allowed (`allow`/`deny`, `schedule` cron, `duration`, `applications`, `clusters`, `manualSync`). Denied automatic syncs show in `argocd app get` conditions; manual sync may be allowed by `manualSync: true`.
- RBAC (`argocd-rbac-cm` `policy.csv`): roles bound to OIDC groups/users (`g, team-payments, role:payments-dev`); policies like `p, role:payments-dev, applications, get, payments/*, allow`, `sync`, `create`, `delete`, and `applicationsets`. UI/CLI permissions come from `argocd-rbac-cm`; Kubernetes API permissions still come from the target cluster's RBAC/service account.
- SSO users/admins: map OIDC groups, then grant project roles; default `admin` should not be used for humans in production.

## Notifications and observability

- Argo CD Notifications (`argocd-notifications-cm`, subscriptions via annotations or default triggers) for sync failures, degraded health, new revisions.
- Metrics (`argocd_app_info`, `argocd_app_sync_total`, controller/repo-server metrics) and alerting on `OutOfSync`/`Degraded` longer than a threshold.
- Audit: Git history + Argo CD application history (`argocd app history`) together answer "who/what changed when".

## Drift and break-glass

- Drift is a live change not in Git: controllers (HPA, cert-manager, ALB controller, node autoscalers) legitimately mutate fields; humans `kubectl edit` illegitimately. Distinguish via `argocd app diff` and events/logs; configure `ignoreDifferences` only for legitimate controllers.
- Break-glass: make the direct change to restore service, then immediately commit the equivalent change to Git (or revert the commit that caused the issue) so Git and live converge. With `selfHeal: true`, manual edits are reverted automatically — coordinate so the fix isn't undone mid-incident.
- After a `git revert`, Argo CD syncs the reverted desired state; `argocd app rollback` is faster for pure cluster rollback but leaves Git pointing at the bad revision until you revert it too.
