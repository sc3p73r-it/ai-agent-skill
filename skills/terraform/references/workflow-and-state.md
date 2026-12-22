# Workflow and State

## Command reference

| Command | Purpose | Notes |
| --- | --- | --- |
| `terraform init` | Download providers/modules, configure backend | `-upgrade` to update providers/modules intentionally; `-migrate-state` when changing backend |
| `terraform fmt -recursive` | Canonical formatting | `-check` in CI |
| `terraform validate` | Syntax/type validation | Does not call APIs; run after `init` |
| `terraform plan -out=tfplan` | Compute diff | Save the plan so apply matches review |
| `terraform show tfplan` / `-json` | Inspect plan | `terraform show -json tfplan | jq ...` for CI checks |
| `terraform apply tfplan` | Apply a reviewed plan | Applying without a plan file prompts interactively — avoid in automation |
| `terraform refresh` / `plan -refresh-only` | Reconcile state with real resources | `-refresh-only` + `apply` updates state only; investigate why drift exists before accepting it |
| `terraform state list` | List state resources | Read-only |
| `terraform state show <addr>` | Inspect one resource | Read-only |
| `terraform output` | Show outputs | `-json` for scripting |
| `terraform console` | Evaluate expressions | Useful for debugging functions/locals |
| `terraform graph` | Dependency graph (DOT) | Debug ordering |
| `terraform providers` | Show provider requirements | `providers schema -json` for attributes |
| `terraform workspace list/select/new` | Workspace management | See caveats below |
| `terraform force-unlock <id>` | Release a stuck lock | Only after confirming no apply is running |
| `terraform taint` / `-replace=<addr>` | Force replacement | Prefer `terraform plan -replace=<addr>` for visibility |
| `terraform destroy` | Destroy managed resources | Destructive; confirm target and approval |

`terraform` and `opentofu` (`tofu`) are CLI-compatible for most everyday workflows; check version-specific feature support (e.g. state encryption in OpenTofu, `use_lockfile` in newer Terraform).

## State backend (AWS example)

```hcl
terraform {
  required_version = ">= 1.6"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
  backend "s3" {
    bucket       = "my-tf-state"
    key          = "prod/network/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true   # S3-native locking in newer Terraform (>= 1.10); otherwise use dynamodb_table
    # dynamodb_table = "terraform-locks"   # legacy lock table, still supported
  }
}
```

- Backend blocks cannot use variables — use `-backend-config=...` files per environment or separate root modules.
- Enable bucket versioning (and optionally MFA delete) so state history is recoverable.
- State contains all resource attributes in plaintext — treat the bucket and its readers as highly privileged; restrict KMS key access too.
- Each root module (environment/component) gets a unique `key` prefix.

## Workspaces vs separate state

- Workspaces isolate state within one backend key prefix; good for ephemeral or low-risk variations.
- They share the same credentials and backend configuration — weak isolation for prod vs dev across different accounts.
- For strong isolation, use a separate root module per environment/account with its own backend key (often via Terragrunt or per-env directories/`-backend-config`).
- Avoid implicit `terraform.workspace`-driven differences that are easy to miss; make environment differences explicit via variables.

## Drift and state recovery

- Drift = real infrastructure diverged from state (manual console changes, external automation). `plan` shows it; decide whether to revert the change in code or adopt it into state.
- If a resource was deleted outside Terraform, plan proposes to recreate it — confirm that's desired, or remove/import accordingly.
- If state is corrupted or locked: rely on backend versioning to restore an earlier object version; do not hand-edit JSON unless absolutely necessary (and always back up first).
- If someone else holds the lock, verify their apply isn't running before considering `force-unlock`.
