# Workloads and Networking

## Compute options

| Option | Best for | Notes |
| --- | --- | --- |
| EKS managed node groups | Most general workloads | AWS handles AMI/version rollout, supports launch templates, multiple groups per cluster |
| Self-managed nodes | Custom AMIs/bootstrapping | You own ASG, AMI updates, draining |
| Fargate profiles | Small, bursty, low-ops pods | No DaemonSets, no privileged pods, no hostPath; pods must match a profile's namespace/labels |
| Karpenter | Dynamic, diverse workloads; cost optimization | Replaces Cluster Autoscaler; provisioners are now `NodePool` + `EC2NodeClass`; supports Spot/On-Demand, consolidation, drift |

Taints and tolerations separate workload classes (e.g. GPU, Spot-only, system components) across node groups.

## VPC CNI and IP planning

- Pods get VPC IPs from the node's subnet → size subnets generously; watch ENI/IP limits per instance type.
- IP exhaustion symptoms: pods stuck `Pending` with "failed to assign an IP address".
- Mitigations: larger subnets, prefix delegation (`ENABLE_PREFIX_DELEGATION=true`), custom networking (secondary CIDR for pods), or instance types with more ENIs.
- `aws-node` (VPC CNI DaemonSet) manages ENIs/IPs; usually runs with the node role's CNI policy, but a dedicated IRSA/Pod Identity role is cleaner.

## Ingress and load balancing

Use the **AWS Load Balancer Controller** (installed via Helm/IRSA or Pod Identity), not the legacy in-tree cloud provider for new clusters:

- `Ingress` (networking.k8s.io) → provisions ALB; annotations control scheme (internet-facing/internal), subnets, ACM certificate (`alb.ingress.kubernetes.io/certificate-arn`), target type (`ip`), health checks, and `listen-ports`.
- `Service` of type `LoadBalancer` → NLB; annotations control internal scheme, cross-zone, health checks, and `target-type: ip`.
- One Ingress per ALB by default; use IngressGroup to share an ALB across Ingresses.
- Internal-only? Set the internal scheme annotation and ensure subnets are private.
- Ingress resources can be distributed across namespaces; the controller watches all namespaces by default.

## Storage

- Install `aws-ebs-csi-driver` with an IAM role. Create a default `gp3` StorageClass (built-in `gp2` default is legacy) with `allowVolumeExpansion: true` and a sensible `reclaimPolicy`.
- EBS volumes are zonal — a pod with an EBS PVC can only be scheduled in that AZ unless it's a StatefulSet pinning to one pod/AZ, or you use a CSI driver that supports multi-AZ topologies (e.g. EFS for shared storage).
- For shared read-write-many needs, use EFS (EFS CSI driver) or S3 via SDK.

## Autoscaling

- **Workload level**: HPA (needs metrics-server or Prometheus Adapter/KEDA for custom metrics); VPA for right-sizing recommendations; KEDA for event-driven scaling.
- **Node level**: Karpenter (preferred) or Cluster Autoscaler; managed node groups with ASG scaling also possible but less flexible.
- Set PodDisruptionBudgets so node drains and Spot interruptions don't take out the whole service.

## Workload hygiene

- Set `resources.requests`/`limits` — scheduler and autoscalers rely on requests.
- Add `readinessProbe`/`livenessProbe`; avoid overly aggressive liveness restarts during startup.
- Use `topologySpreadConstraints` across AZs for HA.
- Use dedicated ServiceAccounts for every workload that talks to AWS.
- NetworkPolicies require a CNI that enforces them (VPC CNI network policy support must be enabled, or use Calico); security groups for pods is an alternative.

## When to use EKS vs ECS

- **EKS**: Kubernetes ecosystem/portability, complex multi-service platforms, existing k8s skills and tooling (Helm, Argo CD/Flux, operators).
- **ECS**: simpler AWS-native model, no control plane/node ops (Fargate), lower operational overhead — good default if you don't need the Kubernetes ecosystem.
