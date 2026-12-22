# Deployments and Troubleshooting

## Rollout strategies

| Strategy | How it works | When to use |
| --- | --- | --- |
| Rolling update (default) | Service starts new tasks, waits for them to be healthy, then drains old ones; controlled by `deploymentConfiguration.minimumHealthyPercent` and `maximumPercent` | Most stateless services |
| Rolling + circuit breaker | Same, but detects repeated task failures, stops the deployment, and rolls back to the previous task definition when combined with rollback | Recommended default for production |
| Blue/green (CodeDeploy) | Two target groups; CodeDeploy shifts traffic according to a deployment config and optionally runs hooks | Need zero-downtime with instant traffic shift, or test traffic before cutover |
| External / daemon | No scheduler-managed rollout | Custom controllers, or one-task-per-node agents |

Typical rolling settings: `maximumPercent: 200`, `minimumHealthyPercent: 100` (needs spare capacity) or `100` / `50` to save cost.

## Reading a deployment

- `describe-services` → `deployments[]`: `status` (PRIMARY/ACTIVE), `rolloutState`, `runningCount`, `failedTasks`, `rolloutStateReason`.
- `events[]` shows scheduler messages such as "unable to place a task because no container instance met all of its requirements".
- Target group health: new tasks become `healthy` after the health check passes; `draining` targets linger until deregistration delay expires.

## Common failure signatures

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `CannotPullContainerError` | No route to ECR (private subnet without NAT/VPC endpoints), bad image URI/tag, execution role lacks ECR permissions | Add ECR/S3/STS endpoints or NAT; check `executionRoleArn`; verify the image exists in the same region |
| `ResourceInitializationError` | Agent cannot create ENI or reach required endpoints | Check subnet IP capacity, security groups, NAT/endpoints |
| Task exits immediately, `exitCode` non-zero | App crash, bad config/env, missing secret | Read CloudWatch logs; check secret ARN and KMS permissions for the execution role |
| Task stays `PROVISIONING` then stops | Insufficient capacity / subnet IPs exhausted / Fargate size unsupported | Check subnet free IPs, task size, service quotas |
| ALB returns 502/503/504 | Target port mismatch, security group blocks ALB → task, health check path wrong, app slow to start | Verify `containerPort` vs target group port, SG ingress from ALB SG, health check path/grace period |
| Deployment stuck repeating tasks | Failing health checks, port already bound, insufficient memory | Inspect stopped task reason and logs; adjust `healthCheckGracePeriodSeconds`; add circuit breaker rollback |
| `unable to place a task` | EC2 launch type: no container instance matches CPU/memory/attributes/AMIs | Add capacity or lower task size; check instance registration |

## Useful debugging steps

1. Confirm the service is on the task definition revision you think it is (`taskDefinition` field).
2. Find stopped tasks: `list-tasks --desired-status STOPPED` and inspect `stoppedReason`, `stopCode`, and each container's `reason`.
3. Stream logs from the log group; look for app startup errors.
4. Verify security groups: ALB SG → task SG on `containerPort`; task SG egress to dependencies.
5. For Fargate in private subnets: confirm routes to NAT or interface/gateway endpoints for `ecr.api`, `ecr.dkr`, `s3` (gateway), `logs`, `sts` (and `secretsmanager`/`ssm`/`kms` if used).
6. Check service quotas if scaling fails (tasks per service, ENIs per instance type).

## Rollback

```bash
# Find the prior revision, then:
aws ecs update-service --cluster <c> --service <s> --task-definition <family>:<previous-rev>
aws ecs wait services-stable --cluster <c> --services <s>
```

With a circuit breaker, ECS does this automatically when the deployment fails. With CodeDeploy blue/green, stop the deployment or reroute traffic to the original target group.
