# Application Patterns

## Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: payments-prod
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io   # cascade-delete resources when the Application is deleted
spec:
  project: payments
  source:
    repoURL: https://github.com/org/gitops.git
    targetRevision: main
    path: apps/payments/overlays/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: payments
  syncPolicy:
    automated:
      prune: true          # delete resources removed from Git
      selfHeal: true       # revert drift on live resources
    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
      - PruneLast=true
      - ApplyOutOfSyncOnly=true
    retry:
      limit: 5
      backoff: { duration: 5s, factor: 2, maxDuration: 3m }
  revisionHistoryLimit: 10
```

- `automated` omitted → manual sync only (UI/CLI `argocd app sync`). Good for prod with change approval.
- `selfHeal: true` reverts manual `kubectl` edits; without it, drift shows `OutOfSync` and waits for sync.
- `prune: true` deletes live resources no longer in Git — treat with care. `PruneLast=true` prunes after other sync operations.
- `syncOptions` worth knowing: `CreateNamespace=true`, `ServerSideApply=true` (large CRDs/objects, field ownership), `RespectIgnoreDifferences=true`, `FailOnSharedResource` (default true), `Replace=true` (rare, e.g. immutable fields), `Validate=false` (last resort for unsupported CRDs).
- `finalizers: [resources-finalizer.argocd.argoproj.io]` makes deleting the Application delete its resources. Omit for apps whose resources should survive Application deletion.
- `ignoreDifferences` example (HPA-managed replicas; comment why):

```yaml
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas
```

## Helm and Kustomize sources

```yaml
# Kustomize overlay
source:
  repoURL: https://github.com/org/gitops.git
  targetRevision: main
  path: apps/payments/overlays/prod
  kustomize:
    images: []        # optional; usually CI updates tags in kustomization.yaml

# Helm chart in a repo
source:
  repoURL: https://charts.example.com        # or an OCI URL / Git repo
  chart: payments
  targetRevision: 1.4.2                     # pin exact chart version
  helm:
    releaseName: payments
    valueFiles:
      - values-prod.yaml
    parameters:
      - name: image.tag
        value: "1.4.2"
```

Keep the rendered output deterministic; avoid random/`now` functions in charts. Helm hooks are separate from Argo CD hooks — prefer Argo CD annotations on plain manifests, or `PreSync` Jobs as plain resources.

## AppProject

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: payments
  namespace: argocd
spec:
  description: Payments team
  sourceRepos:
    - https://github.com/org/gitops.git
    - https://charts.example.com
  destinations:
    - server: https://kubernetes.default.svc
      namespace: payments
    - server: https://kubernetes.default.svc
      namespace: payments-*
  clusterResourceWhitelist:
    - group: ""
      kind: Namespace
  namespaceResourceBlacklist:
    - group: ""
      kind: ResourceQuota
    - group: ""
      kind: LimitRange
  syncWindows: []          # optional: e.g. allow/deny deploy windows
```

- `destinations` with namespace patterns limits blast radius. Avoid `namespace: "*"` for team projects with cluster-admin-like permissions.
- `clusterResourceWhitelist` blocks cluster-scoped resources unless allowed. `sourceRepos` blocks unexpected repos/forks.

## ApplicationSet

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: payments
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - list:
        elements:
          - env: dev
            cluster: https://kubernetes.default.svc
          - env: prod
            cluster: https://kubernetes.default.svc
  template:
    metadata:
      name: "payments-{{.env}}"
    spec:
      project: payments
      source:
        repoURL: https://github.com/org/gitops.git
        targetRevision: main
        path: "apps/payments/overlays/{{.env}}"
      destination:
        server: "{{.cluster}}"
        namespace: "payments-{{.env}}"
      syncPolicy:
        automated: { prune: true, selfHeal: true }
        syncOptions: [CreateNamespace=true]
```

- Generators: **list** (explicit elements), **clusters** (one App per registered cluster, with `{{name}}`/`{{server}}`), **git** directories/files (discover apps by folder, `pathParamPrefix`/`values` from files), **matrix/merge** (combine e.g. cluster × env), **pullRequest** (preview envs per PR).
- Enable `goTemplate: true` for cleaner templating; validate rendered templates carefully — a bad generator output can delete/create many Applications.
- ApplicationSet controller deletes generated Applications when elements disappear (ownerReferences) unless `syncPolicy.preserveResourcesOnDeletion: true`.

## Sync waves and hooks

- Annotate resources with `argocd.argoproj.io/sync-wave: "-1"` (integer, lower runs first, default 0). Typical order: CRDs/namespaces/operators at `-2`..`-1`, migrations `PreSync`, workloads `0`, smoke tests `PostSync`.
- Hooks: `argocd.argoproj.io/hook: PreSync | Sync | PostSync | SyncFail | Skip`; add `argocd.argoproj.io/hook-delete-policy: BeforeHookCreation` or `HookSucceeded` for Jobs. Hook resources are not part of normal health/prune.
- Waves only order resources **within one sync operation**; cross-Application dependencies need separate Apps or health checks (or `argocd.argoproj.io/hook`-based gating/custom health checks).
