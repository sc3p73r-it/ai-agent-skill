# Installation and Bootstrap

Argo CD is usually installed in its own namespace (`argocd`) and then manages other namespaces/clusters. Keep its own configuration declarative in Git where possible. Verify current chart/version values in the Argo CD docs before copying examples.

## Install options

### Helm (declarative, recommended when Git is already your workflow)

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm install argocd argo/argo-cd \
  --namespace argocd --create-namespace \
  --version <chart-version> \
  -f values.yaml
```

Typical `values.yaml` concerns:

- `server.service.type`: `ClusterIP` behind an ingress, or `LoadBalancer`/NodePort. `server.insecure` only when TLS terminates at the ingress/ALB.
- Ingress / Gateway: `server.ingress.enabled`, host, TLS secret; for AWS ALB use the AWS Load Balancer Controller annotations and `target-type: ip` (Argo CD server has `server.service.port` / gRPC, and the ALB controller needs `backend-protocol`/gRPC settings for the repo-server/CLI).
- `server.replicas`, `repoServer.replicas`, `applicationSet.replicas`, `controller.replicas` for HA; `redis-ha.enabled`.
- `configs.params."server\.insecure"`, `configs.cm` (e.g. `timeout.reconciliation`, `applicationsetcontroller.enable.leader.election`), `configs.rbac` for RBAC policy CSV.
- `global.domain` / `server.service` for URLs; `notifications` if you want sync-failure alerts.
- SSO: `configs.cm` with `dex.config` or an OIDC provider, or `configs.rbac` mapping OIDC groups to Argo CD roles.

### Plain manifests

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
# or ha/install.yaml for HA
```

For production, download a pinned release tag's manifests and commit them (or install via Helm from a pinned version) rather than applying `stable` at runtime.

### Declarative setup

Instead of clicking in the UI or using `argocd repo add` / `argocd cluster add`, declare resources:

- Repositories: Secrets labeled `argocd.argoproj.io/secret-type: repository` with `url`, `type`, `project`, and auth fields (`sshPrivateKey`, `password`, `username`), or GitHub App fields.
- Cluster registrations: Secrets labeled `argocd.argoproj.io/secret-type: cluster` (with `name`, `server`, `config` JSON including bearer token/TLS data) or `argocd cluster add` then export.
- Projects: `AppProject` manifests.
- Argo CD config: ConfigMaps `argocd-cm`, `argocd-rbac-cm`, `argocd-cmd-params-cm`.

If you use the Argo CD Operator or the "declarative setup" section in docs, manage those Secrets via your IaC/secrets system rather than plaintext Git.

## Root app-of-apps bootstrap

```
gitops/
├── bootstrap/
│   └── root.yaml              # applied by the initial bootstrap command
└── clusters/
    └── prod/
        ├── kustomization.yaml
        ├── projects/
        └── apps/
            ├── argocd.yaml
            ├── ingress.yaml
            └── workloads.yaml
```

`bootstrap/root.yaml` is an Application that points at `clusters/prod` with `recurse: true` (or at an apps directory) and automated sync + prune:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root-prod
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/gitops.git
    targetRevision: main
    path: clusters/prod
    directory:
      recurse: true
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

Bootstrap: apply `root.yaml` once (`kubectl apply -f bootstrap/root.yaml` or let Terraform/CI do it). From then on, apps in `clusters/prod/apps/` are created by Argo CD and manage themselves (including Argo CD itself if you include an `argocd` app).

Alternative: an `ApplicationSet` with a cluster generator + git generator creates one Application per cluster/env, avoiding hand-written Applications.

## Registering clusters and repos

```bash
argocd login <argocd-host> --sso   # or --username admin --password
argocd repo add https://github.com/org/gitops.git --username <bot> --password <token>
argocd cluster add <kube-context> --name prod --project platform
```

- `argocd cluster add` installs a service account (with cluster-admin by default) in the target cluster; for least privilege, customize the `argocd-manager` RBAC or pre-create a scoped ServiceAccount + cluster Secret.
- Destination `server: https://kubernetes.default.svc` means "the cluster Argo CD runs in".
- Restrict which projects can deploy where via `AppProject.spec.destinations`.

## Verification

```bash
kubectl -n argocd get pods
argocd version
argocd app list
argocd app get root-prod
kubectl -n argocd get applications
```
