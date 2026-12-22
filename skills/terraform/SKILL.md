---
name: terraform
description: Use when writing, reviewing, or running Terraform/OpenTofu configurations, including init/plan/apply workflows, remote state and backends, modules, imports, drift, provider/resource changes, and AWS infrastructure as code.
---

# Terraform

## When to use

- Writing or reviewing `.tf` files, modules, variables, and outputs
- Running `terraform init/plan/apply` or diagnosing plan/state errors
- Configuring remote state, backends, workspaces, or state migration
- Importing existing resources, refactoring resources (`moved` blocks), or handling drift
- Provisioning or changing AWS infrastructure (VPCs, EKS, ECS, IAM, S3, RDS, etc.)

## Default workflow

1. **Inspect before changing**: read `versions.tf`/provider pins, backend config, and the existing state (`terraform state list` is read-only; be careful with anything else). Check which workspace/var-file targets which account.
2. **Confirm target**: make sure the AWS profile/account and region are what you expect (`aws sts get-caller-identity`) and that the backend key is the intended environment. Never let a prod apply happen by accident from a dev shell.
3. **Edit**, then:
   ```bash
   terraform fmt -recursive
   terraform init            # -upgrade only when intentionally changing providers/modules
   terraform validate
   terraform plan -out=tfplan   # review the diff carefully
   terraform show tfplan
   terraform apply tfplan       # only after review/approval
   ```
4. **Review plans for risk**: replacements (`-/+`) of stateful resources (databases, volumes, EKS node groups), IAM/permission changes, security group opens, and unexpected destroys.
5. **Commit** code and lock file (`.terraform.lock.hcl`); never commit state or plan files.

## Guardrails

- **Never commit** `*.tfstate*`, `.terraform/`, `*.tfplan`, or plaintext secret values (`.tfvars` with credentials, `secret_key`, etc.). Use remote backends with encryption and locking.
- **Always `plan` and read the diff before `apply`**; on production, apply a saved plan reviewed by someone else (or via CI approval).
- Avoid `-target` except for recovery/debugging; it leaves partial state drift. Avoid `terraform destroy` without an explicit request and a clear target check.
- `terraform state rm/mv`, `force-unlock`, and `taint` change state semantics — confirm intent and back up state (or rely on backend versioning) first.
- Prefer `moved {}` blocks over `terraform state mv`, and `import {}` blocks over ad-hoc `terraform import` so refactors are reviewable and repeatable.
- Pin providers and modules (`version = "~> x.y"` / exact) and commit `.terraform.lock.hcl`.
- Mark secret variables/outputs `sensitive = true`; remember state still contains values — restrict state access.
- Use separate state (not necessarily workspaces) per environment/account when blast radius or credentials differ.
- Run checks in CI: `fmt -check`, `validate`, `plan`, and a policy/lint step (tflint, checkov/tfsec, OPA) where available.

## References

- `references/workflow-and-state.md` — commands, backend/state setup, workspaces, drift and refresh
- `references/module-patterns.md` — repo/module layout, variables/outputs, AWS provider patterns
- `references/operations.md` — imports, moved blocks, refactoring, upgrades, targeted operations
- `references/safety-checklist.md` — pre-apply review checklist and common pitfalls
