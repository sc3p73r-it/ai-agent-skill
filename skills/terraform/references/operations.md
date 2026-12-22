# Operations

## Importing existing resources

Modern Terraform (>= 1.5) supports import blocks — reviewable and repeatable:

```hcl
import {
  to = aws_s3_bucket.logs
  id = "my-existing-logs-bucket"
}

resource "aws_s3_bucket" "logs" {
  bucket = "my-existing-logs-bucket"
}
```

```bash
terraform plan   # will show "will be imported", review other changes
terraform apply
```

CLI alternative (state-only, not recorded in code): `terraform import aws_s3_bucket.logs my-existing-logs-bucket`. For resources in modules, the address includes indexes, e.g. `module.network.aws_subnet.private["us-east-1a"]`.

Import IDs vary per resource/provider — check the resource docs (`terraform providers schema -json` or the registry page) before running. After import, run a plan and reconcile any attribute differences (tags, defaults) so the next plan is clean.

## Moving/renaming resources (`moved` blocks)

```hcl
moved {
  from = aws_instance.web
  to   = aws_instance.app
}

moved {
  from = aws_subnet.private[0]
  to   = aws_subnet.private["us-east-1a"]
}
```

- Commit `moved` blocks so everyone's state (and module users) migrate on the next apply; keep them until all environments/clusters have applied them.
- Prefer moving from `count` to `for_each` via `moved` blocks rather than `terraform state mv`, which is manual and error-prone.
- `terraform state mv` is still the escape hatch when blocks can't express the change; back up state first, and be aware CI/other operators' states won't know about it.

## Handling replacements safely

- `plan` marks in-place updates, replacements (`-/+` or `+/-`), and destroys. Read the reason: changed force-new attribute, changed provider, tainted, or index shift.
- Make replacements visible/controlled for stateful resources:
  - `lifecycle { create_before_destroy = true }` when blue/green replacement is possible.
  - `lifecycle { prevent_destroy = true }` to hard-stop accidental destroys.
  - Rename/index shifts: add `moved` blocks rather than letting Terraform destroy and recreate.
- For a single resource replacement: `terraform plan -replace=aws_instance.web -out=tfplan` then apply the saved plan.

## Upgrading Terraform and providers

1. Read the provider/upgrade guide for breaking changes (AWS provider major versions often deprecate arguments/resources).
2. Change constraints (`required_version`, provider `version`) deliberately; run `terraform init -upgrade`.
3. `terraform validate` and `terraform plan`; expect deprecation warnings — resolve before applying.
4. Apply in non-prod first; commit updated `.terraform.lock.hcl` (use `terraform providers lock` for multiple platforms if CI runs a different OS/arch).
5. For state upgrades after a Terraform minor/major upgrade, run plan in a non-prod copy first; backend versioning lets you roll back the state object if needed.

## Refactoring and state surgery

- Split/merge root modules: move resources between states with `terraform state mv` (or `removed` blocks + import blocks in newer versions). Always plan on both sides after.
- Remove a resource from management without destroying it: `removed { from = aws_x.y lifecycle { destroy = false } }` (Terraform >= 1.7) or `terraform state rm` — then remove the config. Prefer the declarative `removed` block.
- Taint only when a resource must be recreated in place (`terraform plan -replace=...` is the visible alternative).
- State lock stuck: confirm no active run in CI/other shells, then `terraform force-unlock <lock-id>`.
- Corrupted state: restore a prior object version from S3 versioning first; hand-edit only as a last resort after backing up.

## Common error messages

| Error | Meaning | Resolution |
| --- | --- | --- |
| `Error acquiring the state lock` | Another apply/plan holds the lock | Wait, verify no run is active, then `force-unlock` if truly stale |
| `Backend initialization required` | Backend changed or `.terraform` missing | `terraform init` (or `-reconfigure` / `-migrate-state` as appropriate) |
| `Provider produced inconsistent result after apply` | Provider bug or API returning a different value than planned | Upgrade/pin provider; check known issues; possibly import/adjust config |
| `Invalid legacy provider address` | State written by old provider namespace | `terraform state replace-provider` per upgrade guide |
| `Resource already exists` | Import needed or index collision | Use `import` block / `moved` block |
| `Cycle` in dependency graph | Mutual references between resources/modules | Break cycle via separate resources/data sources/locals |
| `Error: Unsupported argument` after provider upgrade | Deprecated/removed attribute | Follow provider upgrade guide; move to new resource |
| Plan shows constant diff (e.g. tags/metadata) | Provider/API normalization or external controller conflict | Compare `ignore_changes` vs fixing source; document why |
