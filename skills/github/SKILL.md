---
name: github
description: Use when working with GitHub repositories, issues, pull requests, code reviews, Actions workflows, releases, branch protection/rulesets, or the gh CLI, including CI debugging and repository security.
---

# GitHub

## When to use

- Creating, reviewing, or merging pull requests and managing issues
- Writing or debugging GitHub Actions workflows and CI failures
- Configuring branch protection, rulesets, CODEOWNERS, or environments
- Cutting releases, tagging versions, or publishing packages
- Auditing repository security (tokens, secrets, Dependabot, CodeQL)

## Concept map

| Concept | Meaning |
| --- | --- |
| Repository | Code + issues + PRs + Actions + releases; permissions are per-repo/org |
| Issue / PR | PRs are issues with a diff; both support labels, assignees, milestones, projects |
| Review | Approve / request changes / comment; approvals can be dismissed on new pushes |
| Checks | Status checks from Actions or external CI; required checks gate merges |
| Actions workflow | YAML in `.github/workflows/`; triggered by events, runs jobs on runners |
| `GITHUB_TOKEN` | Per-run token scoped by the workflow `permissions:` block |
| Environment | Deployment target with protection rules, reviewers, and environment secrets |
| Ruleset / branch protection | Required reviews, checks, linear history, signed commits, push restrictions |
| Release | Git tag + notes + optional assets; packages can be published to GHCR |

## Default workflow

1. **Confirm context**: `gh auth status`, `git remote -v`, `gh repo view`, and the current branch. Check whether the repo uses a fork/PR model or direct branches.
2. **Work on a branch**: create a descriptively named branch, commit in small logical units, push, and open a PR (`gh pr create --fill` or with a full description).
3. **Watch checks**: `gh pr checks --watch`; on failure inspect `gh run view <run-id> --log-failed`.
4. **Review**: read the full diff, not just the summary; verify tests, migrations, and security-sensitive changes. Approve or request changes with specific comments.
5. **Merge** with the repo's chosen strategy (squash is common); delete the branch; confirm the default branch CI is green afterward.
6. **Release** with a semver tag and generated notes (`gh release create vX.Y.Z --generate-notes`).

## Guardrails

- **Never force-push** shared branches (`main`, release branches) or rewrite history others may have pulled. Force-push only your own PR branch, and prefer `--force-with-lease`.
- **Never commit secrets**; if one leaks, rotate it immediately — removing the commit is not enough. Enable secret scanning and push protection.
- Use **least-privilege `permissions:`** in workflows (`contents: read` by default, add only what a job needs). Avoid long-lived cloud keys; prefer OIDC.
- **Pin third-party actions to a full commit SHA** for supply-chain safety, and review what they do. `@v4` tags can move.
- Don't run untrusted fork code with secrets: `pull_request` withholds secrets from forks; `pull_request_target` runs in the base context and is dangerous if it checks out and executes PR code.
- Treat `GITHUB_TOKEN`/PATs as credentials: prefer the built-in token or a GitHub App; scope PATs minimally and set expirations.
- Required checks and approvals exist for a reason — don't bypass rulesets/admin protection to "just merge".
- PR descriptions should explain **why**, risk, rollout/rollback, and testing done. Keep PRs small enough to review.
- Releases are immutable contracts: don't move or reuse a published tag; cut a new patch instead.

## References

- `references/cli-cheatsheet.md` — `gh` commands for repos, issues, PRs, Actions, releases, API
- `references/pull-requests-and-reviews.md` — PR workflow, review practices, merge strategies, protection
- `references/actions-ci.md` — workflow anatomy, triggers, caching, OIDC, debugging, security
- `references/releases-and-security.md` — releases, packages, secret scanning, Dependabot, rulesets
