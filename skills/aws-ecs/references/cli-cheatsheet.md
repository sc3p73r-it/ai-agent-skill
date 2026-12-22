# ECS CLI Cheatsheet

Assume a default region/profile is configured; add `--profile` / `--region` or set `AWS_PROFILE`, `AWS_REGION`.

## Identity and context

```bash
aws sts get-caller-identity
aws configure list
aws ecs list-clusters
aws ecs describe-clusters --clusters <cluster>
```

## Inspect services and deployments

```bash
aws ecs list-services --cluster <cluster>
aws ecs describe-services --cluster <cluster> --services <service> \
  --query 'services[0].{desired:desiredCount,running:runningCount,pending:pendingCount,td:taskDefinition,deployments:deployments}'
# Recent events (newest first)
aws ecs describe-services --cluster <cluster> --services <service> \
  --query 'services[0].events[0:10].[createdAt,message]' --output table
```

## Tasks and logs

```bash
aws ecs list-tasks --cluster <cluster> --service-name <service> --desired-status STOPPED
aws ecs describe-tasks --cluster <cluster> --tasks <task-arn> \
  --query 'tasks[0].{lastStatus:lastStatus,stopCode:stopCode,stoppedReason:stoppedReason,containers:containers[].{name:name,lastStatus:lastStatus,exitCode:exitCode,reason:reason}}'
aws logs tail /ecs/<family> --follow --since 30m
```

## Task definitions

```bash
aws ecs describe-task-definition --task-definition <family> --query 'taskDefinition'
aws ecs list-task-definitions --family-prefix <family> --sort DESC
aws ecs register-task-definition --cli-input-json file://taskdef.json
aws ecs deregister-task-definition --task-definition <family>:<rev>   # inactive, not deleted
```

## Deploy and scale

```bash
aws ecs update-service --cluster <cluster> --service <service> \
  --task-definition <family>:<rev> --force-new-deployment
aws ecs wait services-stable --cluster <cluster> --services <service>
aws ecs update-service --cluster <cluster> --service <service> --desired-count <n>
```

## Exec into a running container (requires `enableExecuteCommand` on the service)

```bash
aws ecs execute-command --cluster <cluster> --task <task-id> \
  --container <container-name> --interactive --command "/bin/sh"
```

`execute-command` needs the SSM Session Manager plugin locally and an `ssmmessages` endpoint/VPC path plus task role permissions.

## Debugging checklist

1. `describe-services` → `deployments[].failedTasks`, `rolloutState`, events.
2. `list-tasks --desired-status STOPPED` → `describe-tasks` → `stoppedReason`, container `reason`/`exitCode`.
3. CloudWatch Logs for the stopped task (log stream prefix `ecs/<container>` or `ecs/<family>`).
4. Target group → registered targets and health check status.
5. Security groups, subnets, and route table for the task ENIs.
