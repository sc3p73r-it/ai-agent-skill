---
name: incident-response
description: Use when responding to or preparing for production incidents, including severity classification, triage and mitigation, incident command, stakeholder communication, on-call handoffs, runbooks, and blameless postmortems.
---

# Incident Response

## When to use

- A production system is down, degraded, or at risk and you need to organize the response
- Classifying severity, paging the right people, or escalating
- Deciding whether to roll back, fail over, scale, or disable a feature
- Writing status updates, running an incident bridge, or handing off on-call
- Writing a postmortem, action items, or improving runbooks after an incident
- Preparing on-call rotations, severity definitions, or incident process

## Roles and concepts

| Term | Meaning |
| --- | --- |
| Incident | An unplanned degradation or outage affecting users or business, or an imminent risk thereof |
| Severity | Impact-based classification (SEV1–SEV4) that drives paging, cadence, and escalation |
| Incident Commander (IC) | Coordinates response, makes decisions, owns communication cadence — not necessarily the person fixing |
| Operations lead / responders | Investigate and apply mitigations; one change at a time |
| Communications lead | Owns status updates, stakeholder/exec comms, status page |
| Scribe | Timeline, decisions, actions, who did what and when |
| Mitigation | Restoring service (rollback, failover, flag off, scale); distinct from root-cause fix |
| Runbook | Step-by-step procedure for a known alert/failure mode, linked from alerts |
| Postmortem | Blameless review producing systemic fixes and tracked action items |

## Default workflow

1. **Assess impact, not cause**: who is affected, what can't they do, since when, how bad? Declare an incident early — it's cheaper to downgrade than to declare late.
2. **Assign severity** using the impact table; page the on-call/IC for SEV1/SEV2.
3. **Open a channel/bridge** and assign roles (IC, ops, comms, scribe) proportional to severity.
4. **Stabilize first**: check recent changes (deploys, config, flags, infra, certs, quotas, dependencies) and apply the safest mitigation (usually rollback or feature-flag off).
5. **Communicate on a fixed cadence** with facts, impact, actions in progress, and next update time. Don't speculate on cause externally.
6. **One change at a time**, logged in the timeline. Capture evidence (logs/metrics/snapshots) before restarts or destructive actions where possible.
7. **Resolve** when symptoms are gone and metrics are stable; monitor for a defined period; downgrade or close with a final update.
8. **Postmortem** within a few business days for SEV1/SEV2: timeline, contributing factors, and owned action items with due dates.

## Guardrails

- **Mitigate before root-cause.** Users care about restoration; diagnosis can continue afterward.
- **Don't change multiple things at once** — you lose the ability to attribute cause and can worsen the outage.
- **Preserve evidence** before restarting/redeploying if it's safe to do so (logs, heap dumps, metrics snapshots, `describe` output).
- **Avoid destructive or irreversible actions** under pressure (deleting data/volumes, force-deleting resources, mass restarts). Prefer reversible mitigations.
- **No blame**: focus on systems, incentives, and safeguards. "Human error" is a starting point for investigation, not a root cause.
- **Change freeze** during an active incident except for mitigations; coordinate through the IC.
- **Be honest in updates**: state what's known, what's unknown, and when the next update is — never invent ETAs or causes.
- **Escalate early**: vendor support (AWS/GCP/Azure, SaaS), database/network specialists, leadership for SEV1 with customer/business impact.
- **Don't close prematurely**: watch for recurrence after mitigation; confirm recovery with the same signals that detected the issue.

## References

- `references/severity-and-process.md` — severity levels, roles, declaration, lifecycle, handoffs, runbook template
- `references/triage-and-mitigation.md` — first-minutes checklist, change correlation, mitigation playbook, evidence capture
- `references/communication.md` — status update templates, cadence, stakeholder comms, bridge etiquette
- `references/postmortems.md` — blameless postmortem structure, contributing factors, action items, review process
