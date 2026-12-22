# Module Patterns

## Repository layout

Two common shapes — pick one and stay consistent:

```
# Per-environment root modules (strong isolation)
infra/
├── modules/                 # reusable child modules (vpc, eks, service)
│   └── service/
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf
│       └── versions.tf
└── envs/
    ├── dev/
    │   ├── backend.tf       # key = "dev/..."
    │   ├── main.tf
    │   ├── providers.tf
    │   ├── variables.tf
    │   └── terraform.tfvars
    └── prod/ ...

# Or component stacks: infra/network, infra/eks, infra/apps each with own state
```

Or a single root module using workspaces when environments share an account/backend and isolation needs are modest.

### File conventions inside a module

- `versions.tf` — `required_version`, `required_providers` with version constraints; keep provider `source`/`version` only in root modules (child modules just declare `required_providers`).
- `providers.tf` (root) — provider configuration, default tags: `default_tags { tags = local.tags }`.
- `variables.tf`, `outputs.tf` — with descriptions and types; add `validation` blocks for constraints (CIDRs, allowed env names, etc.).
- `main.tf` — resources; `locals.tf` for computed values; `data.tf` for data sources.
- `README.md` + generated docs (terraform-docs) for reusable modules.
- `.terraform.lock.hcl` committed in root modules (and shared modules as appropriate for your workflow).

## Writing good variables

```hcl
variable "instance_type" {
  description = "EC2 instance type for the service nodes"
  type        = string
  default     = "m6i.large"

  validation {
    condition     = can(regex("^[a-z][a-z0-9-]*\\.[a-z0-9]+$", var.instance_type))
    error_message = "instance_type must look like m6i.large."
  }
}

variable "db_password" {
  type      = string
  sensitive = true
}
```

- Prefer objects with explicit optional attributes (`optional(string, "default")`) over many loose variables for module inputs.
- Use `for_each` (maps/sets) over `count` for resources that may be reordered or selectively removed — `count` shifts indices and causes unintended replace/destroy.
- Avoid variable defaults that encode environment-specific values; pass them per environment.
- Mark outputs `sensitive` where needed, but remember sensitive values still live in state.

## Module usage and versioning

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "<pin a current release from the registry>"

  name = "prod"
  cidr = "10.20.0.0/16"
  azs  = ["us-east-1a", "us-east-1b", "us-east-1c"]

  private_subnets = ["10.20.1.0/24", "10.20.2.0/24", "10.20.3.0/24"]
  public_subnets  = ["10.20.101.0/24", "10.20.102.0/24", "10.20.103.0/24"]

  enable_nat_gateway     = true
  single_nat_gateway     = false   # one per AZ for HA in prod; true saves cost in dev
  enable_dns_hostnames   = true
  enable_dns_support     = true
}
```

- Pin registry modules by `version`; internal modules by Git tag/ref (`git::https://...?ref=v1.2.0`) — never a moving branch for production.
- Avoid deep module nesting; pass needed values explicitly rather than reaching into module internals.
- Keep modules focused on one concern; don't wrap a single resource unless it encodes real policy/defaults.
- Expose outputs the consumers need; don't over-expose internals.

## AWS provider patterns

- `provider "aws" { region = var.region; default_tags { tags = local.tags } }`; use `alias` providers for cross-region/cross-account resources (`providers = { aws = aws.replica }`).
- `data "aws_caller_identity" "current" {}`, `aws_region`, `aws_availability_zones` to avoid hardcoded account IDs/regions.
- Use `aws_iam_policy_document` data sources for readable IAM policies; avoid wildcard `Action`/`Resource` in production.
- `lifecycle { prevent_destroy = true }` on stateful/critical resources (databases, KMS keys, state buckets); `ignore_changes` selectively with a comment explaining why (e.g. autoscaler-managed `desired_size`, but then make sure Terraform doesn't fight it).
- Use `create_before_destroy` where zero-downtime replacement is required and dependencies allow.
- For large imports of existing infrastructure, `import {}` blocks; for changes to resource addresses, `moved {}` blocks.

## Testing and CI

- `terraform fmt -check -recursive`, `terraform validate`, `terraform plan` in PRs (with read-only credentials or a plan-only role).
- Lint/scan: `tflint`, `checkov`/`tfsec`/`trivy config`, `terraform-docs` checks, OPA/conftest policies.
- Native tests: `.tftest.hcl` with `terraform test` (or Terratest) for modules with real logic.
- Apply only from CI with reviewed saved plans and per-environment approvals; avoid long-lived admin keys — prefer OIDC federation to an IAM role.
