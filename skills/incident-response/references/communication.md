# Communication

## Status update template

```
**Incident:** <short title> (<incident-id>) — SEV<n>
**Status:** Investigating | Identified | Monitoring | Resolved
**Time:** <HH:MM UTC>
**Impact:** Who/what is affected and how (customer-facing wording).
**Current status:** What we know and what we're doing right now.
**Actions:** Concrete steps in progress with owners.
**Next update:** <HH:MM UTC or "in 30 min">
```

Example:

```
**Incident:** Checkout API 5xx errors (INC-142) — SEV2
**Status:** Identified
**Time:** 14:20 UTC
**Impact:** ~25% of checkout attempts failing in US region; EU unaffected.
**Current status:** Errors started at 14:02 UTC, correlated with payments-api v1.4.2 rollout.
**Actions:** Rolling back payments-api to v1.4.1 (owner: @alice); monitoring error rate.
**Next update:** 14:50 UTC
```

## Cadence by severity

| Severity | Internal updates | External/status page |
| --- | --- | --- |
| SEV1 | Every 15–30 min (or at each meaningful change) | Initial within ~15–30 min, then every 30–60 min |
| SEV2 | Every 30–60 min | Initial if customer-visible; then as appropriate |
| SEV3 | At start, on significant change, on resolution | Only if customer-facing |
| SEV4 | Ticket updates | No |

Always send an update at the promised next-update time even if nothing changed ("still investigating X; next update at HH:MM"). Silence erodes trust faster than bad news.

## Audience and content

- **Responders**: technical details, hypotheses, actions, owners, blockers — in the incident channel.
- **Support/customer-facing teams**: what to tell customers, which features are affected, workarounds, expected update time.
- **Executives/leadership**: business impact, customer impact, whether a workaround exists, who is leading, next update time; keep concise and factual.
- **Customers/status page**: plain language, impact and workaround, no speculation, no internal tool names or blame, commit to update cadence.

Statuses: **Investigating** (we know something is wrong), **Identified** (cause or mitigation identified, working on it), **Monitoring** (mitigation applied, watching recovery), **Resolved** (service restored and stable; postmortem to follow).

## Dos and don'ts

- **Do** state facts and what is unknown; give next update time.
- **Do** distinguish "mitigated" from "fixed" — service may be restored by rollback while root cause is unknown.
- **Do** correct earlier updates promptly and clearly if new information contradicts them.
- **Don't** speculate about cause or give ETAs you can't justify ("should be fixed in 5 minutes").
- **Don't** blame individuals, vendors, or teams in updates.
- **Don't** promise compensation/credits unless authorized; route legal/PR-sensitive issues through the right owners.
- **Don't** leak customer data, secrets, internal credentials, or exploit details in updates.

## Bridge and channel etiquette

- One authoritative channel; IC runs it. Use threads for side investigations and summarize findings back.
- Before any production change: announce what you will do, wait for IC acknowledgment, do it, report the result.
- Avoid multiple people running commands on the same system simultaneously; coordinate through the IC.
- Keep the channel free of unverified guesses presented as facts; label hypotheses clearly.
- If the incident lasts hours: rotate roles, schedule breaks, and hand off with a written summary (see `severity-and-process.md`).

## Closing message

```
**Resolved** — <title> (INC-142) — SEV2
**Time:** 15:35 UTC
**Duration:** 1h 33m (14:02–15:35 UTC)
**Impact:** ~25% of US checkout attempts failed for 18 minutes; residual elevated latency until 15:20 UTC.
**Mitigation:** Rolled back payments-api to v1.4.1; error rate back to baseline.
**Follow-up:** Postmortem scheduled; action items tracked in <link>.
```

## Handoff template

```
Handoff <HH:MM UTC> — IC: <outgoing> → <incoming>
Severity/status:
What we know:
What we've tried (and results):
Current hypothesis / open questions:
Next actions and owners:
Next scheduled update:
Links: channel, doc/timeline, dashboards, ticket
```
