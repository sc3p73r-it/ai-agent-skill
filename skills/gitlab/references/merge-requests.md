# Merge Requests

## Workflow

- Branch from an up-to-date default branch with a descriptive name (`feat/billing-invoices`, `fix/retry-timeout`).
- Push and open an MR early (draft is fine) to get pipeline feedback and review comments.
- MR description: problem, approach, risk, rollout/rollback, testing, linked issue (`Closes #123`).
- Keep MRs small and single-purpose; split refactors from behavior changes.
- Draft/WIP MRs shouldn't be merged; mark ready when the pipeline and description are complete.

## Review and approval

- Approvals are governed by project/group approval rules (e.g. N approvals, code owner approval, security team for sensitive paths).
- `CODEOWNERS` routes reviewers automatically; approval rules can require specific roles/groups.
- Discussions must usually be resolved before merge (configurable); use suggestions for small fixes.
- New commits can reset approvals depending on project settings ("Prevent approval by author", "Reset approvals on push") — re-request review after changes.
- Review for correctness, tests, security (authz, injection, secrets), backwards compatibility, migrations, and observability.
- Use **merge checks**: pipeline must succeed, all discussions resolved, approvals satisfied, no conflicts.

## Merge strategies

| Strategy | Result |
| --- | --- |
| Merge commit | Preserves branch commits + merge commit |
| Squash | One commit on the target branch; requires a clean squash message |
| Fast-forward | Only if the branch is rebased and linear history is enforced |

- **Merge trains** queue MRs so each merges only after passing the pipeline against the updated target — useful on busy `main` branches to avoid semantic conflicts.
- **Auto-merge** merges when the pipeline/checks succeed (`glab mr merge --when-pipeline-succeeds`).
- Delete the source branch on merge unless the workflow depends on keeping it.

## Protected branches and push rules

- Protected branches restrict who can push/merge and whether force-push is allowed; `main` is protected by default in many setups.
- Protected tags prevent moving/deleting release tags.
- Push rules can block secrets, require signed commits, reject unsigned commits, or enforce commit message formats.
- Merge request approval settings can require re-approval after new commits, block author self-approval, and require approvals from specific groups.

## Common problems

| Problem | Cause / fix |
| --- | --- |
| "Pipeline must succeed" blocks merge | Required job failed/skipped; `glab ci status`; retry failed jobs; check `rules` so the job runs for MR pipelines |
| "Approvals required" | Approval rule unsatisfied or reset after a push; request review from the required role/group |
| Merge conflict | `glab mr checkout <n>`, merge/rebase target, resolve, push |
| Pipeline doesn't run for MR | `workflow: rules`/job `rules` exclude `merge_request_event`; fix rules |
| Job skipped but marked required | `rules` with `when: never`, or `allow_failure`/manual job; adjust required pipeline config |
| Fork MR missing variables | Protected/CI variables aren't exposed to fork pipelines by default; don't weaken protection — use a maintainer-run pipeline if needed |
| Can't push to `main` | Protected branch; open an MR |
| Duplicate pipelines | Both branch and MR pipelines trigger; add `workflow: rules` to pick one |
| Merge train stuck | Earlier MR failed or was removed; check train status and rerun the failing pipeline |
