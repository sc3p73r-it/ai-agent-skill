---
name: code-review
description: Use when reviewing pull requests, merge requests, diffs, or uncommitted changes for bugs, security issues, performance, maintainability, and missing tests, producing prioritized, actionable feedback without modifying code.
---

# Code Review

## When to use

- Reviewing a pull request, merge request, commit range, or working-tree diff
- Pre-merge quality, security, or performance review
- Self-review before requesting review
- Assessing risk of a change (migrations, config, auth, infra, dependencies)
- Writing review comments or a formal review summary

## Core principles

1. **Read-only by default**: review and comment — do not edit, commit, push, approve, or merge unless explicitly asked. If asked to fix, do so as a separate, clearly requested step after the review.
2. **Findings over narrative**: the reviewer's job is to find real problems and risks, not to summarize the diff. Short summary + specific findings.
3. **Correctness first**, then security, data safety, reliability, performance, maintainability, tests. Style/formatting is for linters unless it harms readability.
4. **Only review what changed**: focus on the diff and its direct impact; note pre-existing issues separately and don't block on unrelated cleanup.
5. **Every finding is actionable**: location (`path:line`), what's wrong, why it matters, and a suggested fix. Include confidence; if unsure, ask a question instead of asserting.
6. **Be specific and kind**: critique the code, not the author; explain the impact; acknowledge good decisions.

## Workflow

1. **Define the diff**: base and head (e.g. `git diff origin/main...HEAD`, `gh pr diff <n>`, `glab mr diff <n>`). Confirm you're reviewing the intended scope, not local uncommitted noise.
2. **Understand intent**: read the PR/MR description, linked issue, and commits. If intent is unclear, ask before deep-diving.
3. **Map the change**: list changed files; open each; check callers/consumers of changed functions/types/config (`rg` for references). Read surrounding code, not just modified lines.
4. **Check CI and tests**: are tests present/updated, do they actually cover the new behavior, are checks green?
5. **Walk the checklists**: correctness → security → data/migrations → reliability → performance → tests → maintainability (see references).
6. **Validate each candidate finding**: trace the failing path, confirm the bug/risk exists, check whether existing code/guards handle it. Drop false positives.
7. **Write the review** in the output format below. If asked to post it on GitHub/GitLab, post as comments/review only when requested and with appropriate permissions.

## Output format

```
## Summary
<1–3 sentences: what the change does and the overall verdict>

## Verdict
Approve | Comment | Request changes — one-line rationale

## Findings

### Blocker
- **`path:line`** — <what is wrong and why it matters>. <Suggested fix>. (confidence: high)

### High / Medium / Low
...

### Nits (optional)
...

## Questions
- <genuine ambiguity about intent or requirements>

## What looks good
- ...

## Test gaps
- ...
```

Severity guide:

- **Blocker**: data loss/corruption, security vulnerability, broken core functionality, backwards-incompatible change without migration, incident risk.
- **High**: likely bug in a common path, missing authorization, resource leak, missing critical test, unsafe migration.
- **Medium**: edge-case bug, performance issue at expected scale, poor error handling, fragile coupling.
- **Low / Nit**: naming, readability, minor duplication, optional improvements — never block on these alone.

## Guardrails

- **Do not change files or apply fixes** during a review; propose diffs in comments if helpful.
- **Don't invent bugs**: "looks fine" is acceptable when you've verified; don't manufacture findings to seem thorough. Distinguish "I verified X" from "I suspect Y".
- **Don't flag linter/style issues** the repo's tooling already enforces; focus on behavior.
- **Security findings need evidence**: describe the attack path or preconditions, not vague "insecure" labels. Never paste real secrets/credentials into review output — reference location and redact.
- **Scope discipline**: huge unrelated refactors, missing changelog/docs are not blockers unless the repo requires them.
- **Large diffs**: if unreadable or mixing refactor + behavior, call that out as a process risk and review the highest-risk areas first (auth, data, money, infra, concurrency).
- **Don't approve or merge** unless explicitly instructed; don't push commits to the PR branch.
- **Be pragmatic about certainty**: use "blocker" only for verified severe issues; mark assumptions clearly.

## References

- `references/diff-and-context.md` — getting the right diff, mapping impact, large diffs, CI and history
- `references/correctness-checklist.md` — logic, edge cases, errors, concurrency, APIs, migrations, compatibility
- `references/security-checklist.md` — authn/authz, injection, secrets, SSRF, crypto, supply chain, cloud/IAM
- `references/performance-tests-and-comments.md` — performance review, test quality, comment templates, examples
