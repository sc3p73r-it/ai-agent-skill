---
name: gitops-argocd
description: Use when designing, deploying, or troubleshooting GitOps workflows with Argo CD, including Application/AppProject/ApplicationSet definitions, app-of-apps, sync waves and hooks, Kustomize/Helm overlays, drift and OutOfSync issues, RBAC, multi-cluster and multi-env setups, and CI image promotion.
---

# GitOps with Argo CD

## When to use

- Structuring a Git repository for Argo CD (app-of-apps, per-cluster/per-env dirs, Kustomize/Helm overlays)
- Writing `Application`, `AppProject`, or `ApplicationSet` manifests
- Configuring auto-sync, self-heal, pruning, sync waves, hooks, or `ignoreDifferences`
- Installing or bootstrapping Argo CD and registering clusters/repositories
- Debugging `OutOfSync`, `Degraded`, `Progressing`, sync failures, or unexpected pruning
- Setting up CI → Git → Argo CD promotion flows, secrets handling, and progressive delivery

## Concept map

| Object / idea | Role |
| --- | --- |
| `Application` | Links a Git source (path + targetRevision) to a destination cluster/namespace with sync policy |
| `AppProject` | Tenancy boundary: allowed repos, destinations, resource kinds, sync windows, roles |
| `ApplicationSet` | Generates many Applications from generators (list, cluster, git dirs/files, matrix, PR) |
| App-of-apps | An Application that points at a directory of other Application manifests; bootstraps the rest |
| Source types | Plain YAML, Kustomize (`kustomization.yaml`), Helm (`Chart.yaml`/`values.yaml`), Jsonnet, plugins |
| Sync policy | `automated` (prune, selfHeal), `syncOptions`, `retry`; manual sync when omitted |
| Sync waves / hooks | `argocd.argoproj.io/sync-wave` ordering and `argocd.argoproj.io/hook` (`PreSync`, `Sync`, `PostSync`, `SyncFail`) |
| Health / sync status | `Synced`/`OutOfSync` and `Healthy`/`Progressing`/`Degraded`/`Suspended` computed from live vs desired |
| Live state | Argo CD applies from Git to the cluster; it does **not** build images or push to Git |

## Default workflow

1. **Desired state in Git**: one repo (or repo pair) with a clear layout, e.g. `clusters/<env>/...` plus shared `apps/` or Helm charts/overlays. Every manifest Argo CD applies is committed and reviewed.
2. **Bootstrap once**: install Argo CD declaratively (Helm/manifests kept in Git, applied by a bootstrap step) and create a root app-of-apps pointing at `clusters/<env>/root` (or use `ApplicationSet` per cluster). After bootstrap, Argo CD manages itself.
3. **Change via PR**: edit manifests (or bump image tags in the deployment repo from CI), merge to the tracked branch.
4. **Reconcile**: Argo CD auto-detects the commit (webhook for fast detection; polling fallback) and syncs if automated, or shows `OutOfSync` for manual sync.
5. **Verify**: `argocd app get <app>` / UI shows `Synced` + `Healthy`; check managed resources and events when not.
6. **Rollback**: `git revert` and let sync apply it, or `argocd app rollback <app> <history-id>` for an immediate state rollback (note it does not update Git — follow up with a revert).

## Guardrails

- **Git is the only source of truth**; don't `kubectl apply` or edit live resources and expect it to stick (selfHeal reverts; without selfHeal it shows drift). Break-glass changes must be back-ported to Git.
- **Enable auto-prune deliberately**: removing a manifest from Git will delete the live resource. Use `PruneLast=true`/waves and `ApplyOutOfSyncOnly` where appropriate, and protect critical namespaces.
- **Don't let CI hold cluster admin credentials**: CI only builds and updates Git; Argo CD (inside the cluster) pulls and applies.
- **Secrets never in plaintext Git**: use SOPS, Sealed Secrets, External Secrets Operator, or a vault plugin/parameter; keep decryption keys out of the repo.
- **Pin `targetRevision`** to a branch for GitOps-driven envs (e.g. `main`), or an immutable tag/commit when reproducibility is required; avoid floating Helm chart versions without a lock/renovate policy.
- **Tenancy**: use `AppProject`s per team/env with `sourceRepos`, `destinations` (server + namespace), and `clusterResourceWhitelist`/`namespaceResourceBlacklist`; don't give every app `*`/`*`.
- **`ignoreDifferences` is a last resort**: fix the controller conflict at the source where possible; if used (e.g. HPA-managed replicas, webhook-defaulted fields), scope it to exact fields/paths and comment why.
- **Sync ordering matters**: CRDs and namespaces first (waves `-1`/`-2` or separate apps), then workloads; `PreSync` hooks for migrations, `PostSync` for smoke checks.
- **Resource tracking**: Argo CD labels resources with `argocd.argoproj.io/instance` (label tracking) or uses annotations. Don't rename apps/paths casually — orphaned resources and duplicate ownership cause prune/sync confusion.
- **Cluster registration** with `argocd cluster add` creates a service account with broad permissions; scope it (namespaces, RBAC) per project for multi-tenant clusters.
- **Prefer declarative config in Git** for projects, repos, clusters (or Argo CD declarative setup / config management plugins) over clicking in the UI.

## References

- `references/installation-and-bootstrap.md` — install options, declarative setup, root app-of-apps, repo/cluster registration
- `references/application-patterns.md` — Application/AppProject/ApplicationSet examples, sync policy, waves/hooks, ignoreDifferences
- `references/operations-and-troubleshooting.md` — CLI/UI operations, status meanings, common failure signatures, RBAC, pruning and drift
- `references/repo-layout-and-ci.md` — repo structure, Kustomize/Helm overlays, CI image promotion, secrets, progressive delivery
