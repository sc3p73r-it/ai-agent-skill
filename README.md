# AI Agent Skills

A portable bundle of [Agent Skills](https://agentskills.io) for AWS infrastructure, Terraform, GitOps, code hosting, SRE operations, and read-only code explanation/review. The same `SKILL.md` folders work in OpenCode, Claude Code, Codex, and other agents that follow the open standard.

## Contents

```
ai-agent-skill/
├── README.md
└── skills/
    ├── aws-architecture-diagram/ # draw.io AWS architecture diagrams with verified icons and layouts
    ├── code-explanation/ # read-only walkthroughs of codebases, flows, modules, architecture, diffs
    ├── code-review/      # read-only review of PRs/MRs/diffs: bugs, security, performance, tests
    ├── aws-ecs/          # ECS task definitions, services, Fargate/EC2, ALB, autoscaling, debugging
    ├── aws-eks/          # EKS clusters, node groups, IRSA/Pod Identity, add-ons, ingress, GitOps
    ├── terraform/        # init/plan/apply, state/backends, modules, imports, drift, safety
    ├── gitops-argocd/    # Argo CD Applications/AppProjects/ApplicationSets, sync waves, CI promotion
    ├── github/           # repos, issues, PRs, reviews, Actions, releases, rulesets, security
    ├── gitlab/           # projects, MRs, issues, CI/CD, runners, environments, releases, registry
    ├── kubernetes/       # workloads, probes, resources, networking, storage, RBAC, kubectl debugging
    ├── observability/    # Prometheus/PromQL, Grafana, logs, traces, SLOs, alerting
    ├── incident-response/# severity, triage/mitigation, comms, on-call handoffs, postmortems
    └── linux-troubleshooting/ # CPU, memory, disk, I/O, network/DNS, processes, systemd
```

Each skill is a directory with a `SKILL.md` plus a `references/` folder that is loaded only when needed.

| Skill | Use it for |
| --- | --- |
| `aws-architecture-diagram` | Creating AWS architecture diagrams as editable `.drawio` files with verified AWS4/3D icons, clean layout rules, and PNG/SVG/PDF export |
| `code-explanation` | Explaining code, flows, modules, and diffs **without changing files** (read-only) |
| `code-review` | Reviewing PRs/MRs/diffs for bugs, security, performance, and missing tests (read-only) |
| `aws-ecs` | ECS/Fargate deployments, task definitions, services, load balancers, troubleshooting |
| `aws-eks` | Provisioning and operating EKS, IAM/IRSA/Pod Identity, add-ons, networking, upgrades |
| `terraform` | Writing/reviewing Terraform or OpenTofu, state, modules, imports, drift, safe applies |
| `gitops-argocd` | GitOps design with Argo CD, app-of-apps, sync policies, drift and rollback |
| `github` | Pull requests, reviews, Actions CI, releases, branch protection, `gh` CLI |
| `gitlab` | Merge requests, `.gitlab-ci.yml`, runners, environments, releases, `glab` CLI |
| `kubernetes` | Workloads, probes, resources, Services/Ingress, storage, RBAC, `kubectl` debugging |
| `observability` | PromQL, Grafana dashboards, logs/traces, SLOs, burn-rate alerting, Alertmanager |
| `incident-response` | Severity levels, triage and mitigation, status comms, handoffs, postmortems |
| `linux-troubleshooting` | CPU/memory/disk/I/O/network/DNS diagnosis, systemd, processes, signals |

## How skills work

A skill is a folder containing a `SKILL.md` file with YAML frontmatter:

```markdown
---
name: aws-ecs
description: Use when building, deploying, or troubleshooting Amazon ECS workloads...
---

# AWS ECS

Instructions the agent follows when this skill is selected...
```

Rules that matter for portability:

- `name` is **required**, 1–64 characters, lowercase letters/numbers/hyphens only, and **must match the folder name**.
- `description` is **required**, 1–1024 characters. It is the only text agents see before loading the skill, so state *what* it does and *when* to use it.
- Optional fields: `license`, `compatibility`, `metadata`, `allowed-tools`.
- Supporting files (`references/`, `scripts/`, `assets/`) are read on demand. Keep `SKILL.md` short and put detail in `references/`.

## Where each agent loads skills

| Agent | Personal / global | Project |
| --- | --- | --- |
| **OpenCode** | `~/.config/opencode/skills/<id>/SKILL.md` | `.opencode/skills/<id>/SKILL.md` |
| OpenCode (compat) | `~/.claude/skills`, `~/.agents/skills` | `.claude/skills`, `.agents/skills` |
| **Claude Code** | `~/.claude/skills/<id>/SKILL.md` | `.claude/skills/<id>/SKILL.md` |
| **Codex** (CLI/IDE) | `~/.agents/skills/<id>/SKILL.md` | `.agents/skills/<id>/SKILL.md` |
| **ChatGPT** desktop | Skills added in the app | n/a |
| ChatGPT web | Not available as standalone skills; package as a plugin | n/a |

None of the agents read this bundle in place. Install by copying or symlinking the skill folders into the location the agent scans.

## Install (symlink, recommended)

Symlinks keep one source of truth, so edits here apply everywhere. Both Claude Code and Codex support symlinked skill folders.

```bash
cd ai-agent-skill

mkdir -p ~/.config/opencode/skills ~/.claude/skills ~/.agents/skills

for s in skills/*/; do
  id="$(basename "$s")"
  ln -sfn "$(pwd)/$s" ~/.config/opencode/skills/"$id"
  ln -sfn "$(pwd)/$s" ~/.claude/skills/"$id"
  ln -sfn "$(pwd)/$s" ~/.agents/skills/"$id"
done
```

If you only want one agent, run just the matching `ln` line.

## Install (copy)

Use this when the bundle lives somewhere temporary, or you want each agent to own its copy:

```bash
cd ai-agent-skill

mkdir -p ~/.config/opencode/skills ~/.claude/skills ~/.agents/skills
cp -R skills/* ~/.config/opencode/skills/
cp -R skills/* ~/.claude/skills/
cp -R skills/* ~/.agents/skills/
```

Re-copy after editing the bundle. Do not mix copies and symlinks for the same skill ID — the later-registered location wins.

## Project-scoped install

To share skills with a team, commit them into the repository:

```bash
mkdir -p .opencode/skills .claude/skills .agents/skills
cp -R /path/to/ai-agent-skill/skills/* .opencode/skills/
cp -R /path/to/ai-agent-skill/skills/* .claude/skills/
cp -R /path/to/ai-agent-skill/skills/* .agents/skills/
```

Project skills override personal/global skills with the same ID. Commit only the directories you actually use.

## Invoke and verify

| Agent | Automatic | Explicit |
| --- | --- | --- |
| OpenCode | When the task matches the description | `@aws-ecs` |
| Claude Code | When the task matches the description | `/aws-ecs` |
| Codex | Name-based matching (descriptions may be hidden; see note) | `$aws-ecs` or `/skills` |
| ChatGPT desktop | When relevant | `@aws-ecs` |

Verification:

- **OpenCode:** ask "What skills are available?" or run `/reload` if a new skill is missing.
- **Claude Code:** run `/skills` to list them; ask "What skills are available?".
- **Codex:** run `/skills`, or type `$` and pick a skill.

Codex note: starting in v0.176.0, Codex omits skill descriptions from the initial list by default. Explicit `$skill-id` invocation is the most reliable, or re-enable descriptions in `~/.codex/config.toml`:

```toml
[features]
omit_skill_descriptions = false
```

## Add a new skill

1. Create the folder (kebab-case, matching the intended `name`):

   ```bash
   mkdir -p skills/my-new-skill/references
   ```

2. Create `skills/my-new-skill/SKILL.md`:

   ```markdown
   ---
   name: my-new-skill
   description: What this skill does and when to use it. Include keywords users would naturally say.
   ---

   # My New Skill

   ## When to use
   - ...

   ## Workflow
   1. ...

   ## Guardrails
   - ...

   ## References
   - `references/details.md` — deeper reference material
   ```

3. Put longer material in `references/*.md` and link it from `SKILL.md` with relative paths.

4. Test it: ask a prompt that should trigger it, then invoke it explicitly.

5. Validate the format (optional):

   ```bash
   skills-ref validate skills/my-new-skill
   ```

6. Install it with the symlink or copy commands above.

### Authoring checklist

- [ ] Folder name and frontmatter `name` match, lowercase, hyphen-separated.
- [ ] `description` says both what the skill does and when to use it (≤ 1024 chars).
- [ ] `SKILL.md` is focused (aim for under ~500 lines); details live in `references/`.
- [ ] Commands and examples are copy-pasteable, with placeholders like `<cluster>`.
- [ ] Guardrails cover destructive operations, secrets, and verification.
- [ ] Relative file links resolve from the skill root.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Skill not listed | Folder must contain `SKILL.md`; `name` must match the folder; add a `description` |
| Wrong skill loads | Duplicate ID in another source; the later-registered location wins |
| Claude Code ignores it | Frontmatter YAML malformed; run `claude --debug`, or `claude plugin validate ~/.claude/skills` |
| Codex doesn't auto-trigger | Descriptions are hidden by default in newer versions — invoke with `$id` |
| OpenCode doesn't see it | Confirm it is under a scanned directory; run `/reload` |
| Stale content after editing | Symlinks update immediately; copies must be re-copied; restart the agent if needed |

## References

- Agent Skills specification: <https://agentskills.io/specification>
- OpenCode skills docs: <https://opencode.ai/docs/skills/>
- Claude Code skills docs: <https://code.claude.com/docs/en/skills>
- Codex skills docs: <https://developers.openai.com/codex/build-skills>
