# Networking and Scaling

## Load balancing

- **ALB** (HTTP/gRPC, path/host routing, TLS termination) or **NLB** (TCP/UDP, static IPs, ultra-low latency) forward to a target group.
- With `awsvpc`, the target group must use `target-type: ip` — ECS registers the task ENI's private IP.
- The service's `loadBalancers[].containerName` and `containerPort` must match a port mapping in the task definition.
- Security groups: ALB SG allows inbound from the internet; task SG allows inbound on the container port **from the ALB SG**.
- Health checks: set `healthCheckGracePeriodSeconds` long enough for the app to boot before the ALB marks it unhealthy.
- For HTTPS on the app itself (end-to-end TLS), terminate on the ALB with ACM certificates and keep the target group HTTP; alternatively re-encrypt to the target.

## Private networking on Fargate

Fargate tasks in private subnets still need outbound access to:

- `ecr.api.<region>.amazonaws.com` and `ecr.dkr.<region>.amazonaws.com` (interface endpoints)
- S3 (gateway endpoint) for image layers
- `logs.<region>.amazonaws.com`, `sts.<region>.amazonaws.com` (interface endpoints)
- `secretsmanager` / `ssm` / `kms` if using secrets, and `ssmmessages` + `ec2` for ECS Exec

Add a NAT gateway or the VPC endpoints above; without them tasks fail with `CannotPullContainerError` or `ResourceInitializationError`.

## Service discovery and service connect

- **AWS Cloud Map**: DNS records for services; good for simple service-to-service lookup with `awsvpc`.
- **ECS Service Connect**: proxy sidecar injected by ECS; provides client-side load balancing, retries, and built-in metrics between services in the same namespace. Define `serviceConnectConfiguration` on the service and reference the namespace in the task.
- For multi-service apps, put every service in the same VPC and use security group references (task SG A allows traffic from task SG B) instead of CIDR rules.

## Autoscaling

ECS service scaling uses **Application Auto Scaling**:

- Target tracking on `ECSServiceAverageCPUUtilization`, `ECSServiceAverageMemoryUtilization`, `ALBRequestCountPerTarget`, or custom CloudWatch metrics.
- Scale-in/out cooldowns to avoid thrashing.
- Cluster capacity must scale too: Fargate scales automatically; for EC2 launch type use a capacity provider with managed scaling, or a separate ASG policy reacting to cluster reservation metrics.
- Keep `desiredCount` in code with care: if a service has autoscaling, external IaC should not fight it over desired count.

## Capacity options

- **Fargate**: pay per task; `FARGATE_SPOT` capacity provider gives discounted, interruptible capacity — good for batch/worker services, not ideal as the only provider for latency-sensitive APIs.
- **EC2**: cheaper at steady high utilization; manage AMIs, patching, and capacity providers. Use Spot for workers and on-demand for baseline.
- Spot-interrupted tasks get a 2-minute notice (drain via `SIGTERM`, align `stopTimeout`).

## Cost guardrails

- Right-size task CPU/memory; leftover reserved capacity is billed for Fargate.
- Watch idle ALBs/NAT gateways and CloudWatch log retention (set explicit retention, not "never expire").
- Use Savings Plans / Compute Savings Plans for predictable Fargate usage.
