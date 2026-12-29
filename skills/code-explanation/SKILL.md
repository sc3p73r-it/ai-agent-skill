---
name: code-explanation
description: Use when asked to explain how existing code works, walk through a codebase, trace a request or data flow, summarize a module or architecture, or answer questions about code — without changing any files. Read-only analysis.
---

# Code Explanation (Read-Only)

## When to use

- "How does this function/file/module work?"
- "Walk me through this codebase" / "Where is X handled?"
- "Explain this architecture / request flow / data flow."
- "What does this PR/diff change?"
- Onboarding questions, debugging context, or due-diligence reviews of existing code

## Hard rule: do not change code

This skill is **read-only**.

- Do **not** edit, create, delete, rename, or move files — no "while I'm here" fixes, no formatting, no adding comments or tests.
- Do **not** run mutating commands (installs, migrations, builds that write into the repo, formatters, codegen, `git checkout`/`reset`/`commit`). Read-only commands (`ls`, `cat`, `rg`, `git log/show/diff`, language-aware search) are fine.
- Do **not** change configuration or state to "see what happens". If runtime behavior matters, describe it or suggest a safe experiment for the user to run.
- If the user asks for a fix or change after the explanation, present the explanation first and then switch to the appropriate editing task only when clearly requested.

## Workflow

1. **Clarify scope** (briefly, or infer from context): which file/function/module/repo, what question, and desired depth (high-level overview vs line-by-line). Don't ask unnecessary questions if the intent is clear.
2. **Orient**: map the repo using README/docs, package/build manifests, directory layout, entry points, and config. For a single symbol, locate its definition and callers.
3. **Trace**: follow definitions → references, call graph, data flow, config/env inputs, external dependencies, and tests. Read the actual code — do not rely on names or assumptions.
4. **Explain top-down**:
   - Purpose in 1–3 sentences ("what it does and why it exists").
   - Key components and their responsibilities.
   - Step-by-step flow/control flow with concrete inputs → outputs.
   - Edge cases, error paths, and invariants.
   - Dependencies, side effects, and configuration.
   - Tests and what they reveal about intended behavior.
   - Gotchas, non-obvious behavior, and notable constraints.
5. **Cite evidence**: reference `path/to/file.ext:line` for key claims so the user can verify.
6. **Be honest about limits**: mark inferences as such; if something is outside the inspected code (runtime config, external service), say so.

## Output shape (adapt to size)

```
## Summary
<2–4 sentences: what this does and why>

## How it works
<numbered flow or grouped responsibilities, with file:line citations>

## Key files
- `path:line` — role

## Edge cases / gotchas
- ...

## Open questions
- ... (only if genuinely needed)
```

- For small functions: a short paragraph plus a line-by-line breakdown of tricky parts.
- For modules/requests: numbered step flow with entry point → layers → side effects.
- For architecture: components, boundaries, data stores, communication paths; a Mermaid diagram when it clarifies.
- For diffs: what changed, why it matters, behavior before/after, risks — still without editing.

## Guardrails

- **Explain, don't judge or rewrite.** Avoid prescribing a refactor unless asked; if you spot a likely bug, call it out as an observation with evidence, not a change.
- **Don't paste entire large files**; quote only the relevant lines and cite the rest.
- **Never copy secrets, tokens, or credentials** found in the code into the response; refer to them by location and redact values.
- **Match the audience**: adjust depth for a newcomer vs a maintainer; define domain terms briefly.
- **Verify names and behavior** rather than guessing from conventional naming; if the code contradicts its comments/docs, point that out.
- **Respect scope**: stick to the asked question first; offer related areas as optional next steps.
- **No repo modification via shell shortcuts** (e.g. `sed -i`, `>`, `tee`, `git apply`) — explanation only.

## References

- `references/codebase-mapping.md` — orienting in an unfamiliar repo, manifests, entry points, tests, history
- `references/explanation-templates.md` — templates for functions, modules, flows, architecture, and diffs; worked example
- `references/tracing-and-tools.md` — tracing symbols/callers/config safely with read-only tools
