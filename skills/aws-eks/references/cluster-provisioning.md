# Cluster Provisioning

Always check current AWS docs / module versions before copying pinned versions — EKS Kubernetes versions, add-on versions, and the community EKS Terraform module change frequently.

## Option A: eksctl

```bash
# Create a cluster with a managed node group in the default VPC setup eksctl creates
eksctl create cluster \
  --name prod \
  --region us-east-1 \
  --version 1.32 \
  --nodegroup-name ng-general \
  --node-type m6i.large \
  --nodes-min 2 --nodes-max 6 --nodes 3 \
  --managed \
  --with-oidc \
  --node-ami-family AmazonLinux2023

# Or: create the control plane only, then add node groups separately
eksctl create cluster --name prod --region us-east-1 --version 1.32 --without-nodegroup --with-oidc
eksctl create nodegroup --cluster prod --region us-east-1 --name ng-general --node-type m6i.large --nodes-min 2 --nodes-max 6 --managed

eksctl get cluster --region us-east-1
eksctl get nodegroup --cluster prod --region us-east-1
```

eksctl automatically writes kubeconfig and OIDC provider config when `--with-oidc` is used. Node groups are created in the subnets eksctl created; for production, supply your own private subnets with `--vpc-private-subnets`, `--vpc-public-subnets` (or `--vpc-cidr` + `--node-private-networking`).

## Option B: Terraform

Use the community module `terraform-aws-modules/eks/aws` (pin `version` to a current release from the Terraform Registry) or the `aws_eks_cluster` / `aws_eks_node_group` resources directly. Typical module surface:

```hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "<check registry for current version>"

  cluster_name    = "prod"
  cluster_version = "1.32"

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  cluster_endpoint_public_access = false          # private clusters need VPC endpoints/NAT

  enable_cluster_creator_admin_permissions = true

  eks_managed_node_groups = {
    general = {
      instance_types = ["m6i.large"]
      min_size       = 2
      max_size       = 6
      desired_size   = 3
    }
  }

  cluster_addons = {
    vpc-cni                = { most_recent = true }
    coredns                = { most_recent = true }
    kube-proxy             = { most_recent = true }
    aws-ebs-csi-driver     = { most_recent = true }
    eks-pod-identity-agent = { most_recent = true }
  }
}
```

See `references/identity-and-access.md` for wiring IRSA/Pod Identity roles into the EBS CSI driver and other add-ons.

## Kubeconfig and verification

```bash
aws eks update-kubeconfig --name prod --region us-east-1 --alias prod
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A
aws eks describe-addon-versions --kubernetes-version 1.32 --addon-name vpc-cni
```

## Add-ons

| Add-on | Purpose | Notes |
| --- | --- | --- |
| `vpc-cni` | Pod networking | Can be managed by EKS; needs an IAM role for pod IP/ENI management unless using the node role |
| `coredns` | Cluster DNS | Runs on worker nodes; blocked if all nodes are Fargate/compute-less |
| `kube-proxy` | Service proxy | Managed add-on |
| `aws-ebs-csi-driver` | EBS volumes for PVCs | Needs an IAM role (Pod Identity or IRSA) |
| `eks-pod-identity-agent` | Pod Identity | Required for EKS Pod Identity associations |
| `eks-node-monitoring-agent` | Node diagnostics | Optional |

Install/update via `aws eks create-addon` / `update-addon` or Terraform; keep `resolveConflicts` / conflict resolution set deliberately if you also customize the add-on config via Helm.

## EKS Auto Mode

Newer clusters can enable EKS Auto Mode, which has AWS manage compute (Karpenter-style), networking (VPC CNI/load balancing), and storage (EBS). If enabled, EKS manages several components that would otherwise be self-installed add-ons — check current docs before mixing Auto Mode with custom Karpenter or self-managed CNI config.

## Upgrades

1. Read the EKS Kubernetes version deprecation/compatibility notes.
2. Upgrade the control plane **one minor version at a time** (e.g. 1.31 → 1.32 → 1.33).
3. Update managed add-ons to a version compatible with the new Kubernetes version.
4. Replace/roll node groups with the new AMI/version (managed node group version update or Karpenter drift). Drain workloads gracefully; respect PodDisruptionBudgets.
5. Verify workloads, ingress, and CSI before decommissioning old nodes.
