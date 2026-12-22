# Pull Requests and Reviews

## Branch and PR hygiene

- Branch from the up-to-date default branch; use a descriptive name (`feat/billing-invoices`, `fix/retry-timeout`).
- Keep PRs small and single-purpose. Split refactors from behavior changes.
- Write commits that explain intent; squash or rebase before merge if the repo requires a clean history.
- PR description should cover: problem, approach, risk/blast radius, rollout and rollback, testing, screenshots for UI.
- Link the issue (`Closes #123`) so merging closes it automatically.
- Draft PRs are for early feedback; mark ready when checks pass and the description is complete.

## Reviewing

1. Read the description and linked issue first — understand the intent before the diff.
2. Inspect the full diff (`gh pr diff <n>` or the Files tab), including tests, config, migrations, and dependency changes.
3. Check for: correctness, error handling, security (injection, authz, secrets), backwards compatibility, performance, observability, and missing tests.
4. Leave actionable comments with file/line context; distinguish blocking issues from nits.
5. Approve only when you would be comfortable owning the change. Request changes for real problems, not style preferences enforced by tooling.
6. Re-review after new pushes: approvals may be dismissed depending on repo settings; required checks must pass on the latest commit.

Review states: **Comment** (feedback, no approval), **Approve**, **Request changes** (blocks merge when required). Use "Resolve conversation" only when the concern is addressed.

## Merge strategies

| Strategy | History | Use when |
| --- | --- | --- |
| Squash and merge | One commit per PR on the base branch | Default for most teams; clean, bisectable history |
| Merge commit | Preserves branch commits plus a merge commit | You want the branch topology preserved |
| Rebase and merge | Linear history, individual commits | Commit-by-commit history matters and commits are clean |

Enable **auto-merge** (`gh pr merge --auto`) so merges happen only after required checks/reviews pass. Use a **merge queue** on busy branches to avoid semantic conflicts between concurrently merged PRs.

## Protection and rulesets

Configure on the default/release branches:

- Required approving reviews (and dismissal of stale approvals on new commits)
- Required status checks (CI, security scans) that must pass and be up to date
- Require conversation resolution
- Require linear history / signed commits where policy demands
- Restrict who can push; block force pushes and deletions
- Require deployments to succeed for protected environments
- CODEOWNERS for automatic reviewer routing on sensitive paths

Rulesets can target multiple branches/tags and be layered (org-level + repo-level). Admin bypass should be exceptional and audited.

## Common problems

| Problem | Cause / fix |
| --- | --- |
| Merge blocked: "checks not successful" | A required check failed or is pending; `gh pr checks <n> --watch`; rerun failed jobs if flaky |
| Required check never reports | Workflow trigger doesn't match (e.g. path filters), job skipped, or check name changed |
| Merge conflicts | `gh pr checkout <n>` then rebase/merge base and resolve; push the resolution |
| Approval dismissed after push | Repo dismisses stale approvals; request re-review |
| PR from a fork can't access secrets | By design; maintainers run trusted workflows via `pull_request_target`/`workflow_run` carefully |
| Can't push to branch | Protected branch/ruleset; open a PR instead of pushing directly |
| Accidentally committed to `main` | Revert via PR; don't force-push shared history |
| Large PR hard to review | Split by layer/commit; use draft + stacked PRs |
