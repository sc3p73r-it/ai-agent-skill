# Severity and Process

## Severity levels

Adjust names/definitions to your org; the key is that severity drives response, not blame.

| Severity | Impact examples | Response |
| --- | --- | --- |
| **SEV1** | Full outage or data loss/corruption risk; core flows unavailable for all/most users; security breach with active exposure | Page IC + on-call immediately, exec/business comms, status page, war room, updates every 15–30 min |
| **SEV2** | Major feature degraded for many users; workaround exists; significant SLO burn; partial region/AZ impact | Page on-call, IC for complex cases, updates every 30–60 min |
| **SEV3** | Minor feature degraded, small subset of users, or risk that needs timely attention; no major user impact yet | Ticket/chat during business hours, on-call if it worsens, update as needed |
| **SEV4** | Cosmetic, single-user, or informational issue | Normal backlog/ticket |

Declaration criteria (any one):

- Customer-visible errors, latency, or unavailability beyond SLO
- Data loss/corruption or security exposure (always at least SEV2, escalate fast)
- Critical dependency down with user impact
- A risky change causing unexpected behavior that isn't contained

When unsure, declare **higher** and downgrade once impact is understood. Document the severity change in the timeline.

## Roles

- **Incident Commander (IC)**: owns the response. Decides severity, assigns roles, approves mitigations, keeps cadence, calls handoffs. For small incidents the on-call can be IC and operator, but explicitly say so.
- **Operations/responders**: investigate and execute mitigations. Report findings and proposed actions to IC; don't go rogue on production changes.
- **Communications lead**: status updates, status page, stakeholder/exec messages, customer support coordination.
- **Scribe**: timeline (UTC), decisions, actions, owners, next update time. Can be a shared doc or incident tool.

Rotate roles for long incidents; fatigue causes mistakes.

## Lifecycle

1. **Detect** — alert, synthetic check, customer report, internal report. Capture detection source (useful for postmortem).
2. **Triage** — impact, severity, roles, channel/bridge. Time-box triage; declare.
3. **Mitigate** — stop the bleeding; see `triage-and-mitigation.md`.
4. **Monitor** — confirm metrics stable for a defined window (e.g. 30–60 min) before resolving.
5. **Resolve** — final update, close channel, schedule postmortem.
6. **Learn** — postmortem, action items, runbook/alert improvements.

## On-call handoff template

```
Handoff: <date/time UTC> from <outgoing> to <incoming>

Active incidents:
- <inc-id> | SEV | status | IC | current mitigation | next update time

Watch items / degraded:
- <service>: <symptom, dashboard/alert link, what to check>

Recent changes:
- <deploys, config changes, maintenance, expiring certs>

Scheduled/upcoming:
- <maintenance windows, on-call gaps, vendor follow-ups>

Notes:
- <anything the next person must know>
```

## Runbook template

```
# <Alert / failure mode>

## Symptoms
- Alert name, metric/log signature, customer-visible impact

## Impact / severity guide
- When this is SEV1/2/3

## Quick checks
- Dashboard link, key metrics/queries, logs link, recent changes

## Mitigation steps (safest first)
1. Rollback deploy / disable flag ...
2. Failover / scale ...
3. Escalate to <team/vendor> with <info>

## Verification
- Metrics back within SLO for N minutes; synthetic check green

## Follow-up
- Postmortem needed? Link; known related issues
```

Link every paging alert to its runbook (`runbook_url` annotation).

## Change freeze and comms

- During SEV1/SEV2, freeze non-mitigation changes in the affected systems; IC approves exceptions.
- Keep one authoritative channel; side conversations summarize back into it.
- For multi-team incidents, the IC coordinates dependencies and explicitly asks teams for status/ETA.
- Handoffs happen with a written summary in-channel; the incoming IC acknowledges.
