# Diff and Context

## Getting the right diff (read-only)

```bash
# Working tree
git status --short
git diff
git diff --staged

# Branch vs base
git fetch origin
git diff --stat origin/main...HEAD
git diff origin/main...HEAD
git diff -U5 origin/main...HEAD          # more context around changes

# Commits included
git log --oneline origin/main..HEAD

# PR/MR
gh pr view <n> --json title,body,baseRefName,headRefName,files,statusCheckRollup
gh pr diff <n>
gh pr checks <n>
glab mr view <iid>
glab mr diff <iid>
```

- `A...B` (three dots) diffs from the merge-base; `A..B` compares tips directly. For PR review, use the merge-base form.
- Check you're on the right ref/branch and haven't included unrelated local edits.
- Read the PR description, issue link, and commit messages for intent.

## Map the impact

For each changed symbol, find its callers and consumers:

```bash
rg -n 'changedFunction\(' src/
rg -n 'oldConfigKey|NEW_ENV_VAR' .
```

- **API/contract changes**: callers, clients, serialized payloads, DB columns, events/messages.
- **Config changes**: defaults, deployment manifests, docs, environment parity.
- **Shared utilities/types**: hidden call sites with different assumptions (nullability, units, ordering).
- **Deleted/renamed code**: ensure no dangling imports/references/exports.
- **Generated/lock/vendor files**: skip line-by-line reading; check the meaningful version changes instead.

## Reading beyond the diff

Open the full function/class surrounding the change. Check:

- What invariants existing code relies on; whether new code preserves them.
- Error paths and cleanup code that might be bypassed.
- Tests and fixtures for the touched area — do they still reflect intended behavior?
- Related code touched by the same feature but not in this PR (partial fix?).
- Recent history: `git log -n 5 -- path/to/file` for context on prior fixes/regressions.

## Large or messy diffs

- If the change mixes refactor and behavior, say so early; review the behavior first.
- Prioritize risk: auth, payments/billing, data access/migrations, infra/IAM, concurrency, serialization, public APIs.
- Use `git diff --stat`, `--dirstat`, and per-file diffs to stay oriented; don't skim only the top.
- Skip formatting-only/noise via `git diff -w` (but be aware whitespace-sensitive languages).
- If you can't review everything reliably, say what you covered and what remains.

## CI and checks

- Look at failed checks first — they may reveal the issue without deeper review.
- New tests failing/flaky, skipped tests, or coverage drops are signals.
- Don't re-run or modify CI unless asked; a review can note "CI red on X".

## Scope and verdict

- Approve when the change is correct, safe, and tested; comment when feedback is non-blocking; request changes for blockers/high-severity findings.
- Only post reviews to GitHub/GitLab when the user asks; otherwise present findings locally.
- Do not push, amend, or resolve discussions as part of reviewing.
