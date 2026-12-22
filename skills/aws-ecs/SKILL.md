---
name: aws-ecs
description: Use when building, deploying, or troubleshooting Amazon ECS workloads (Fargate or EC2 launch types), including task definitions, services, load balancers, rolling/blue-green deployments, and autoscaling.
---

# AWS ECS

## When to use

- Creating or editing task definitions, services, or clusters
- Setting up Fargate or EC2 capacity, ALB/NLB integration, or service discovery
- Debugging tasks that fail to start, stop unexpectedly, or fail health checks
- Configuring service autoscaling, rolling deploys, or blue/green deploys

## Concept map

| Concept | Meaning |
| --- | --- |
| Cluster | Logical grouping of capacity and services |
| Task definition | Immutable blueprint (container images, CPU/memory, roles, ports, logging); each change creates a new revision |
| Task | A running instance of a task definition |
| Service | Keeps a desired count of tasks running, registers with a load balancer, drives deployments |
| Capacity provider | Fargate / Fargate Spot, or EC2 Auto Scaling groups |
| Task execution role | Lets the ECS agent pull images, write logs, fetch secrets |
| Task role | Permissions your application code gets via the container credentials endpoint |

## Default workflow

1. **Confirm context**: `aws sts get-caller-identity`, check profile/region/account. Inspect existing resources before changing anything.
2. **Make changes in IaC** (Terraform/CloudFormation) when the change should persist. Use CLI only for inspection, break-glass, or quick experiments.
3. **Update**: for an image-only change, register a new task definition revision (or let your pipeline do it), then `aws ecs update-service --cluster <c> --service <s> --task-definition <family>:<rev>`.
4. **Watch the rollout**: `aws ecs wait services-stable --cluster <c> --services <s>` and read deployment events from `describe-services`.
5. **Verify**: confirm `runningCount == desiredCount`, target group health is `healthy`, and logs look normal.
6. **Rollback**: point the service back at the previous task definition revision; do not mutate revisions in place.

## Guardrails

- Task definitions are **immutable** — a changed definition always gets a new revision.
- **Never** put plaintext secrets in `environment`. Use the `secrets` block backed by Secrets Manager or SSM Parameter Store.
- Keep **execution role** (agent) and **task role** (app) separate and least-privileged.
- For `awsvpc` tasks on Fargate, tasks need a route to ECR, S3, CloudWatch Logs, and STS — NAT gateway or VPC endpoints.
- Set an `alarms`-based deployment circuit breaker with rollback if you want automatic revert on failed deployments.
- Inspect `stoppedReason` and the stopped task's logs before assuming the service config is wrong.
- Prefer `--force-new-deployment` only when re-pulling the same tag; for real changes register a new revision.

## References

- `references/cli-cheatsheet.md` — inspection, deploy, scaling, and debugging commands
- `references/task-definition-patterns.md` — Fargate vs EC2, roles, secrets, logging, health checks
- `references/deployments-and-troubleshooting.md` — rollout strategies, failure modes, common errors
- `references/networking-and-scaling.md` — ALB/NLB, service connect, autoscaling, capacity
