---
name: gitlab
description: Use when working with GitLab projects, merge requests, issues, CI/CD pipelines (.gitlab-ci.yml), runners, environments, releases, container registry, or the glab CLI, including pipeline debugging and security.
---

# GitLab

## When to use

- Creating or reviewing merge requests and managing issues
- Writing or debugging `.gitlab-ci.yml` pipelines, jobs, rules, or DAG dependencies
- Configuring runners, CI/CD variables, environments, or protected branches
- Cutting releases, publishing packages/images, or managing the container registry
- Auditing project security, approvals, tokens, or compliance controls

## Concept map

| Concept | Meaning |
| --- | --- |
| Group / project | Tenancy and permissions; projects live under groups, inherit group settings |
| Merge request (MR) | GitLab's PR equivalent; approvals, discussions, pipelines gate merges |
| Pipeline → stage → job | A pipeline runs stages in order; jobs in a stage run in parallel unless `needs` says otherwise |
| Runner | Agent that executes jobs; shared, group, project, or instance level; selected by tags |
| CI/CD variables | Key/values injected into jobs; can be masked, protected, or scoped by environment |
| Artifacts / cache | Artifacts pass files between stages; cache speeds up repeated dependency installs |
| Protected branch/tag | Restricts push/merge; also gates which protected variables are exposed |
| Environment | Deployment target with tracking, approvals, and protected-environment rules |
| Registry | Built-in container/package registry authenticated with CI job tokens or deploy tokens |
| `glab` | GitLab CLI for repos, MRs, issues, pipelines, releases, variables, API |

## Default workflow

1. **Confirm context**: `glab auth status`, `git remote -v`, `glab repo view`, current branch, and the latest pipeline state (`glab ci status`).
2. **Branch and MR**: create a descriptive branch, push, open an MR (`glab mr create --fill` or `git push -o merge_request.create -o merge_request.target=main`). Use draft MRs for early feedback.
3. **Watch the pipeline**: `glab ci status --live` or the MR's Pipelines tab. On failure, `glab ci trace <job>` for the job log.
4. **Review**: read the diff, verify tests/security, approve or request changes; resolve discussions.
5. **Merge** per project policy (often squash + delete source branch, with a merge train on busy branches), then confirm the default-branch pipeline is green.
6. **Release**: tag and `glab release create vX.Y.Z` with notes and assets.

## Guardrails

- **Never force-push** protected/shared branches. Protected branches also control who can merge and whether pushes are allowed at all.
- **Mask and protect CI variables** that hold secrets; masking hides them in logs, protection limits them to protected branches/tags. Never `echo` secrets or write them to artifacts/cache.
- Prefer **`rules:`** over legacy `only/except`, and add `workflow: rules:` to prevent duplicate branch + MR pipelines.
- **Pin images** (digest or exact tag) and external includes/components; `latest` makes builds non-reproducible.
- Use **protected environments** with approvals for production; don't let arbitrary branches deploy with prod credentials.
- **Project/group access tokens** and deploy tokens should be scoped, expiring, and least-privilege; `CI_JOB_TOKEN` access should be limited to the projects that need it.
- Fork MR pipelines don't get the target project's protected variables by default — don't weaken that to make a pipeline pass.
- Merging with failing/optional jobs should be a deliberate policy decision; required pipelines and approvals exist to gate risk.
- Tags and released artifacts are immutable contracts: don't move a release tag; publish a new patch.
- Keep `CODEOWNERS` and approval rules current so sensitive paths require the right reviewers.

## References

- `references/cli-and-api.md` — `glab` commands for repos, MRs, issues, pipelines, releases, variables, API
- `references/merge-requests.md` — MR workflow, reviews, approvals, merge trains, protected branches
- `references/cicd-pipelines.md` — `.gitlab-ci.yml` anatomy, rules, DAG, caching, OIDC, debugging
- `references/runners-and-security.md` — runners, variables, environments, tokens, security scanning
