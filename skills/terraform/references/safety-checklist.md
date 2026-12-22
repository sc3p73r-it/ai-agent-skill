# Safety Checklist

Use before applying any plan, especially to shared or production accounts.

## Target verification

- [ ] IAM caller identity (`aws sts get-caller-identity`) matches the intended account.
- [ ] Workspace / `-var-file` / backend key selects the intended environment (not accidentally prod from a dev shell).
- [ ] Provider region/aliases point where expected (no hardcoded cross-region surprises).
- [ ] No other apply is in progress (no stale lock from someone else's active run).

## Plan review

- [ ] `fmt`, `validate`, and `plan` ran on the final code; the applied plan file is the reviewed one.
- [ ] Count of resources to add/change/destroy matches expectation (any unexpected destroy is a red flag).
- [ ] Replacements (`-/+` / `+/-`) on stateful resources (RDS/Aurora, EBS, EFS, S3, KMS, EKS node groups, ElastiCache, OpenSearch, IAM roles/policies) are understood and intentional.
- [ ] IAM changes don't over-grant (`Action: "*"`, `Resource: "*"`) and trust policies restrict principals/conditions.
- [ ] Security group / network ACL changes don't open `0.0.0.0/0` on management ports or unintended CIDRs.
- [ ] Public exposure changes (S3 public access block, ALB/NLB scheme, RDS publicly_accessible, EKS endpoint public access) are intentional.
- [ ] Tag changes / `default_tags` understood; don't trigger replacement of immutable resources.
- [ ] `ignore_changes` entries have a comment explaining the external controller that owns the attribute.

## State and secrets

- [ ] Remote backend with encryption and versioning; access restricted to the team/CI role.
- [ ] No state, `.terraform/`, `.tfplan`, or scratch files staged for commit.
- [ ] No plaintext secrets in `.tf`, committed `.tfvars`, or CI logs — use env vars, `sensitive = true`, SOPS, Secrets Manager/SSM data sources, or CI secret stores.
- [ ] Secrets aren't printed in plan output unexpectedly (mark outputs/variables sensitive; be careful with `sensitive` values inside `for_each`/resources).
- [ ] CI uses short-lived credentials (OIDC role assumption) rather than long-lived access keys.

## Operational guardrails

- [ ] `prevent_destroy` on critical stateful resources where appropriate.
- [ ] Stateful resources have backups/PITR before destructive changes (do not delete a database without explicit confirmation and a backup plan).
- [ ] Changes applied to non-prod first when the change touches shared module code.
- [ ] Rollback path known: for code-level revert, `git revert` + plan/apply; for data/state, backend versioning + backups.
- [ ] No `-target` usage in committed CI workflows (only manual recovery, with follow-up full plan).
- [ ] `terraform destroy` only with explicit user request, verified account/env, and confirmation of what will be destroyed; consider `prevent_destroy` to block accidental runs.

## Post-apply

- [ ] Apply exited 0; re-run `terraform plan` and confirm "No changes" (or explain expected drift).
- [ ] Validate resources in console/CLI and via workload health checks (for EKS/ECS: deployments healthy, pods running).
- [ ] Commit code and `.terraform.lock.hcl`; record outputs/links in the change/PR description.
- [ ] If state/plan diffs appeared for resources you didn't touch, investigate drift and document.

## Common pitfalls

- **Autoscaler conflicts**: if EKS node groups/Karpenter or ECS autoscaling manage `desired_size`/`desiredCount`, don't have Terraform fight it — use `ignore_changes` or stop managing that attribute.
- **`count` with lists**: removing an item shifts indexes and recreates resources. Use `for_each` with stable keys.
- **Default provider tags vs resource `tags`**: per-resource tags win on collision; know what `default_tags` applies.
- **Data sources at plan time**: data sources can fail if the underlying resource is being created in the same apply — prefer direct references over data sources for managed resources.
- **Provider upgrades**: minor version bumps can change defaults (e.g. new resource types, deprecated attributes); pin and upgrade deliberately.
- **Workspace confusion**: `terraform.workspace` in resource names can leave orphaned resources across workspaces; verify before switching.
