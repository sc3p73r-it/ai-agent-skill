# Identity and Access

Two independent directions of trust — keep them separate:

1. **Human/tooling → cluster** (who can call the Kubernetes API)
2. **Pods → AWS** (which AWS permissions application workloads get)

## 1. Human/tooling access to the cluster

### Recommended: EKS access entries

EKS access entries associate an IAM principal (role or user) with an EKS access policy or Kubernetes RBAC groups.

```bash
# Grant an IAM role cluster-admin access
aws eks create-access-entry --cluster-name prod --principal-arn arn:aws:iam::123456789012:role/PlatformAdmin
aws eks associate-access-policy --cluster-name prod \
  --principal-arn arn:aws:iam::123456789012:role/PlatformAdmin \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy \
  --access-scope type=cluster

# Namespace-scoped edit access
aws eks associate-access-policy --cluster-name prod \
  --principal-arn arn:aws:iam::123456789012:role/TeamDev \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSEditPolicy \
  --access-scope type=namespace,namespaces=team-a

aws eks list-access-entries --cluster-name prod
```

Common AWS-managed access policies: `AmazonEKSClusterAdminPolicy`, `AmazonEKSAdminPolicy`, `AmazonEKSEditPolicy`, `AmazonEKSViewPolicy`. For finer-grained RBAC, associate Kubernetes groups (`--kubernetes-groups`) and bind ClusterRoles/Roles to those groups with standard RBAC. The authentication mode (`accessConfig.authenticationMode`) controls whether access entries, the `aws-auth` ConfigMap, or both are used.

### Legacy: `aws-auth` ConfigMap

Older clusters map IAM principals to RBAC groups via the `aws-auth` ConfigMap in `kube-system` (`mapRoles`, `mapUsers`, `mapAccounts`). Edit it with eksctl or the console/API — malformed edits can lock everyone out. If a cluster is set up with access entries, manage access there rather than editing `aws-auth` by hand.

## 2. Pod AWS permissions

Never give application permissions to the node IAM role — every pod on the node inherits them. Use one of:

### EKS Pod Identity (preferred for new clusters)

- Install the `eks-pod-identity-agent` add-on (a DaemonSet that serves credentials to pods).
- Create an IAM role whose trust policy allows `pods.eks.amazonaws.com` to assume it (optionally scoped by cluster/namespace/service account conditions).
- Association:

```bash
aws eks create-pod-identity-association \
  --cluster-name prod \
  --namespace payments \
  --service-account payments-api \
  --role-arn arn:aws:iam::123456789012:role/payments-api
```

Pods using that service account automatically receive credentials. No OIDC provider or annotation is required, and role reuse across clusters/namespaces is simpler than with IRSA.

### IRSA (IAM Roles for Service Accounts)

- Register/associate an OIDC provider with the cluster (eksctl `--with-oidc` / Terraform module does this automatically).
- IAM role trust policy federates to the cluster OIDC provider and restricts `sub` to `system:serviceaccount:<namespace>:<service-account>` (and `aud` to `sts.amazonaws.com`).
- Annotate the Kubernetes ServiceAccount:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: payments-api
  namespace: payments
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/payments-api
```

Pods get `AWS_ROLE_ARN` and `AWS_WEB_IDENTITY_TOKEN_FILE` env vars injected by the EKS mutating webhook. Restart pods after adding/removing the annotation.

## Node IAM roles

- Managed node group role typically needs `AmazonEKSWorkerNodePolicy`, `AmazonEKS_CNI_Policy` (unless CNI uses its own IRSA/Pod Identity role), and ECR read permissions (`AmazonEC2ContainerRegistryReadOnly`) if nodes pull from ECR.
- Keep application policies out of this role.
- Private clusters: nodes and pods need routes to ECR, S3 (gateway endpoint), STS, EC2 (for `aws-ebs-csi-driver` and cloud-provider integration), and CloudWatch Logs if used.

## Quick sanity checks

```bash
kubectl auth whoami
kubectl auth can-i list pods --all-namespaces
aws sts get-caller-identity
# Inside a pod:
# cat /var/run/secrets/eks.amazonaws.com/serviceaccount/token   (IRSA / Pod Identity)
# env | grep -E 'AWS_(ROLE_ARN|WEB_IDENTITY|CONTAINER)'
```
