# Task Definition Patterns

## Minimal Fargate task definition (reference JSON)

```json
{
  "family": "web",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "512",
  "memory": "1024",
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::123456789012:role/web-task-role",
  "runtimePlatform": { "cpuArchitecture": "X86_64", "operatingSystemFamily": "LINUX" },
  "containerDefinitions": [
    {
      "name": "web",
      "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/web:1.4.0",
      "portMappings": [{ "containerPort": 8080, "protocol": "tcp" }],
      "environment": [{ "name": "APP_ENV", "value": "prod" }],
      "secrets": [
        { "name": "DB_PASSWORD", "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/db:password::" }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/web",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      },
      "healthCheck": {
        "command": ["CMD-SHELL", "curl -fsS http://localhost:8080/healthz || exit 1"],
        "interval": 30,
        "timeout": 5,
        "retries": 3,
        "startPeriod": 20
      }
    }
  ]
}
```

## Fargate vs EC2

- **Fargate**: no host management; requires `networkMode: awsvpc`; CPU/memory must be a valid size combination (e.g. 256/512, 512/1024..4096, 1024/2048..8192, 4096/8192..30720; 16384 with 32768..122880 on Linux). Check the current AWS sizing table before choosing.
- **EC2**: you manage instances, AMIs, and capacity; `awsvpc` is recommended but other network modes are possible. Keep container instances drained/updated via capacity providers.
- Image tag `latest` makes rollbacks ambiguous — prefer immutable tags or digests. Adding `"image": "...@sha256:..."` pins exactly.

## Roles

- `executionRoleArn`: trusted by `ecs-tasks.amazonaws.com`; grants agent access to ECR pull (`ecr:GetAuthorizationToken`, `ecr:BatchGetImage`, ...), CloudWatch Logs, and secret reads when `secrets` is used.
- `taskRoleArn`: what application code gets from `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI`. Scope to the exact S3 buckets / queues / tables the app needs.
- Never grant application permissions to the execution role or the EC2 instance role as a shortcut.

## Secrets and config

- `secrets[].valueFrom` supports Secrets Manager ARNs (plain name or `:json-key:version-stage:version-id`) and SSM parameters.
- Secrets are injected as env vars. For rotation without task restart, have the app fetch from Secrets Manager using the task role.
- Keep non-sensitive config in `environment` or SSM; keep the task definition file out of Git if it embeds environment-specific ARNs — use Terraform variables instead.

## Logging and observability

- `awslogs` driver needs the log group to exist first (or use `awslogs-create-group: true` with execution role permissions).
- `awslogs-stream-prefix` plus log group `/ecs/<family>` is the common convention.
- For structured multi-line logs, consider `awsfirelens` (Fluent Bit sidecar) to route to CloudWatch, OpenSearch, Datadog, etc.
- Add container `dependsOn` with `condition: HEALTHY` only for sidecars that must start first; the app's ALB health check is separate.

## Sizing notes

- Fargate task CPU is shared across all containers in the task; include sidecars in the total.
- `stopTimeout` defaults to 30s; raise it if your app needs graceful shutdown, and align with ALB deregistration delay.
- Set `readonlyRootFilesystem: true` (with `tmpfs` mounts for writable paths) where the image allows.
