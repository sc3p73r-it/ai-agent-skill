# Troubleshooting and GitOps

## First commands in any EKS incident

```bash
aws sts get-caller-identity
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A --field-selector=status.phase!=Running
kubectl get events -A --sort-by=.lastTimestamp | tail -40
kubectl describe pod <pod> -n <ns>
kubectl logs <pod> -n <ns> --previous
kubectl rollout status deployment/<name> -n <ns>
```

For node-level issues, check the node conditions (`kubectl describe node <node>`) and the instance's console output/serial log or node monitoring agent add-on.

## Failure signatures

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `kubectl` returns `Unauthorized` / `Forbidden` | IAM principal not mapped (access entry missing / wrong role), wrong kubeconfig context, or access policy scope doesn't cover the namespace | Check caller identity, access entries, `aws-auth`; re-run `update-kubeconfig` |
| Pods `Pending`: "Insufficient cpu/memory" | No node capacity matching requests/affinity/taints | Scale node group/Karpenter, adjust requests, check taints/tolerations and topology spread |
| Pods `Pending`: "failed to assign an IP address" | Subnet IP exhaustion or ENI limits hit | Add/larger subnets, prefix delegation, custom networking, bigger instance types |
| `ImagePullBackOff` / `ErrImagePull` | Wrong image/repo, missing ECR permissions, private cluster without ECR endpoints | Check image tag, node/CNI role ECR access, VPC endpoints/NAT |
| `CrashLoopBackOff` | App error, bad config/env/secret, failing dependency | `kubectl logs --previous`; `describe pod` exit code and events |
| `CreateContainerConfigError` | Referenced Secret/ConfigMap key missing | Create/fix the object; verify name/namespace/keys |
| `InvalidIdentityToken` / `AccessDenied` calling AWS from a pod | IRSA annotation/trust policy mismatch, missing OIDC, or Pod Identity agent/association missing | Verify SA annotation or association; trust policy `sub`/`aud`; restart pod |
| Node `NotReady` | CNI not ready, kubelet issue, instance resource pressure, networking/KMS bootstrap issue | Check `aws-node`/`kube-proxy` pods, node events, instance status checks |
| CoreDNS pending/CrashLoop on small clusters | Too few nodes or wrong add-on version/compatibility | Add nodes or scale CoreDNS; align add-on version |
| PVC stuck `Pending` | No default StorageClass, EBS CSI driver not installed/working, wrong AZ | Install EBS CSI, create gp3 default StorageClass, check events |
| Load balancer not created / Ingress no address | AWS Load Balancer Controller missing, wrong IAM, subnet tags (`kubernetes.io/role/elb`, `internal-elb`) missing | Check controller logs, IRSA/Pod Identity, subnet discovery tags |

## EKS-specific checks

```bash
aws eks describe-cluster --name <c> --query 'cluster.{status:status,version:version,health:health,access:accessConfig,oidc:identity.oidc}'
aws eks list-addons --cluster-name <c>
aws eks describe-addon --cluster-name <c> --addon-name vpc-cni
aws eks list-access-entries --cluster-name <c>
kubectl get daemonset -n kube-system aws-node eks-pod-identity-agent
```

Control plane log types (api, audit, authenticator, controllerManager, scheduler) and add-on logs in CloudWatch help if the API server itself is unhappy.

## GitOps on EKS (Argo CD / Flux)

Typical shape:

- **Cluster bootstrap**: Terraform/eksctl creates the cluster, node groups, and IAM; then a bootstrap step (Terraform Helm provider, Argo CD bootstrap, or Flux bootstrap) installs the GitOps controller. After that, the controller installs everything else from Git ("app of apps" for Argo CD, or Kustomize/Helm overlays per cluster).
- **Structure**: a cluster directory (e.g. `clusters/prod/`) referencing shared add-on charts/overlays, with Kustomize overlays or Helm values per environment. Keep secrets out of Git — use SOPS, Sealed Secrets, or External Secrets Operator backed by Secrets Manager/SSM.
- **Argo CD**: register the cluster as a destination, define Applications with sync policies and waves (CRDs/namespaces first, then workloads); enable auto-prune deliberately.
- **Flux**: `GitRepository` + `Kustomization`/`HelmRelease` per cluster; `flux bootstrap` sets up the controller and sync. Kustomize/Helm controllers reconcile the manifests.
- **Ordering and safety**: sync waves / `dependsOn`, health checks, and staged promotion (e.g. PR per environment, or Argo CD Rollouts / Flagger for progressive delivery).
- **Drift**: alert on `OutOfSync`/reconciliation failures; decide whether to self-heal (`selfHeal: true` in Argo CD) or require manual sync for prod.
- **Images**: CI builds images, then updates the manifest repo (tag bump PR, or Argo CD Image Updater); the cluster pulls and applies — CI never holds cluster credentials.

When debugging a sync failure: inspect the Application/Kustomization status and events, compare rendered manifests (`argocd app manifests` / `kubectl kustomize`), check controller logs, and confirm the cluster's RBAC/service account has permission to apply the resources.
