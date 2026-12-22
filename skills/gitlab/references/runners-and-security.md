# Runners and Security

## Runners

| Type | Scope | Typical use |
| --- | --- | --- |
| Instance runner | Whole GitLab instance (admin) | Shared capacity across groups |
| Group runner | All projects in a group | Team/org-standard tooling |
| Project runner | One project | Project-specific dependencies |

- Jobs select runners by **tags**; a job with no matching runner stays pending.
- **Protected runners** only run jobs on protected branches/tags — use them for deploys and anything with prod credentials.
- Executors: `docker`, `kubernetes`, `shell`, `docker-autoscaler`, etc. Prefer ephemeral/isolated executors; `shell` runners persist state and are risky for untrusted code.
- Register with `gitlab-runner register` (URL + token from **Settings → CI/CD → Runners**) or the UI/API; store config in `config.toml`.
- Autoscaling runners on AWS (docker-autoscaler / Fleeting) scale to zero and avoid long-lived build hosts.

## CI/CD variables

- Define at group/project level; scope by **environment** (`--scope`), mark **protected** (only protected branches/tags), and **masked** (hidden in logs).
- Masked values must meet GitLab's masking constraints; masking is not encryption — a transformed value can still leak.
- Never `echo`/`cat` secrets, write them to artifacts/cache, or pass them on command lines that appear in logs.
- Prefer **external secrets** (HashiCorp Vault, AWS Secrets Manager via OIDC, External Secrets Operator) over long-lived values in project settings.
- `CI_JOB_TOKEN` is scoped to the job and can be limited to an allowlist of projects for cross-project access; deploy tokens are per-project, scoped (read/write registry/repo), and should expire.
- Project/group access tokens: minimal scopes, expiration, rotation; audit who created them.

## Environments and deployments

- `environment:name` tracks deployments; `environment:url` links the running app.
- **Protected environments** restrict who can deploy and require approvals; combine with protected branches and protected runners.
- `resource_group` serializes concurrent deploys to the same environment.
- Use `when: manual` for production promotion and keep deploy jobs on protected branches only.
- Deployment history and rollback are visible under **Operate → Environments**.

## Security features

| Feature | Purpose |
| --- | --- |
| Secret detection | Flags committed credentials in pipelines |
| SAST | Static analysis for common vulnerability classes |
| Dependency scanning | Known vulnerabilities in dependencies |
| Container scanning | Vulnerabilities in built images |
| DAST | Dynamic checks against a running app |
| License scanning / SBOM | License compliance and dependency inventory |
| Security policies | Enforce scanners/approval rules across projects |
| Audit events | Track membership, settings, token, and export changes |
| Push rules | Block secrets, require signed commits, restrict file names/sizes |

Enable scanners via templates/components (e.g. `include:template: Security/SAST.gitlab-ci.yml`) or the security configuration UI; results appear in the MR security widget and vulnerability report.

## Supply chain and access

- Pin container images by digest/exact tag; avoid `latest` in CI and deploys.
- Pin included CI templates/components and external scripts to versions/commits.
- Restrict who can create projects, invite outside collaborators, and change protected settings; review group/project members regularly.
- Require 2FA org-wide where available; use SSO/SAML for enterprise.
- Keep deploy keys read-only unless push is required; scope and rotate them.
- Treat `CI_JOB_TOKEN` and registry credentials as short-lived secrets; don't hardcode registry passwords.
- Merge approval rules + protected branches + protected environments are the main guardrails against unreviewed production changes.
