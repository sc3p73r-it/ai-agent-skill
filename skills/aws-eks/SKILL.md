---
name: aws-eks
description: Use when provisioning, configuring, securing, or troubleshooting Amazon EKS clusters and Kubernetes workloads on AWS, including node groups, IRSA/EKS Pod Identity, cluster access, add-ons, kubectl/eksctl workflows, ingress, and GitOps.
---

# AWS EKS

## When to use

- Creating or upgrading EKS clusters, node groups, Fargate profiles, or Karpenter node pools
- Granting IAM users/roles access to the cluster (`kubectl` auth) or AWS permissions to pods
- Installing or troubleshooting EKS add-ons (VPC CNI, CoreDNS, kube-proxy, EBS CSI, Pod Identity agent)
- Wiring ingress/load balancing (AWS Load Balancer Controller), storage, or autoscaling
- Debugging pods stuck in Pending / ImagePullBackOff / CrashLoopBackOff on EKS
- Connecting an EKS cluster to Argo CD or Flux for GitOps

## Concept map

| Layer | Key pieces |
| --- | --- |
| Control plane | AWS-managed API server/etcd; you choose Kubernetes version and public/private endpoint access |
| Data plane | Managed node groups, self-managed nodes, Fargate profiles, or Karpenter-provisioned nodes |
| Networking | VPC CNI (pods get VPC IPs), subnets, security groups, AWS Load Balancer Controller |
| Identity (human) | EKS access entries (recommended) or legacy `aws-auth` ConfigMap + IAM→RBAC mapping |
| Identity (workload) | EKS Pod Identity (recommended) or IRSA (OIDC-based) — never reuse the node IAM role for app permissions |
| Add-ons | `vpc-cni`, `coredns`, `kube-proxy`, `aws-ebs-csi-driver`, `eks-pod-identity-agent`, optionally `eks-node-monitoring-agent` |

## Default workflow

1. **Confirm context**: `aws sts get-caller-identity`, then `aws eks describe-cluster --name <c> --query 'cluster.{v:version,ep:endpoint,access:accessConfig}'` and `kubectl config current-context`. Make sure you are pointed at the intended cluster/account.
2. **Provision in IaC** (managed add-ons, node groups, IAM). Verify module/provider versions against current docs before copying examples.
3. **Get credentials**: `aws eks update-kubeconfig --name <cluster> --region <region>` — then confirm with `kubectl auth whoami` / `kubectl get nodes`.
4. **Apply workloads** via GitOps or Helm; watch rollout with `kubectl rollout status`.
5. **Debug from events and logs**, not guesses: `kubectl get events --sort-by=.lastTimestamp`, `kubectl describe pod`, `kubectl logs --previous`.
6. **Upgrades**: control plane one minor version at a time → update add-ons → roll nodes (new AMI/version). Never skip minor versions.

## Guardrails

- Don't hand-edit the `aws-auth` ConfigMap on clusters that use access entries — manage access through the EKS Access API instead.
- Use IRSA or Pod Identity for pod AWS access, scoped to a single service account and least-privilege IAM policy.
- Node IAM role should only hold `AmazonEKSWorkerNodePolicy`, `AmazonEKS_CNI_Policy` (or better, CNI IRSA), and ECR read access — not application permissions.
- Private clusters need VPC endpoints or NAT for ECR, STS, EC2, and other AWS APIs used by nodes/pods.
- Pin cluster and add-on versions; check the EKS version/add-on compatibility matrix before upgrading.
- One cluster per environment (or stronger isolation) — do not share prod and non-prod namespaces on one cluster without strong policy boundaries.

## References

- `references/cluster-provisioning.md` — eksctl/Terraform provisioning, add-ons, kubeconfig, upgrades
- `references/identity-and-access.md` — access entries, aws-auth, IRSA, EKS Pod Identity
- `references/workloads-and-networking.md` — nodes, Karpenter, VPC CNI, ingress, storage, scaling
- `references/troubleshooting-and-gitops.md` — failure signatures, debug commands, Argo CD/Flux pointers
