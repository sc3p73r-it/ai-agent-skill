# Blameless Postmortems

## Principles

- **Blameless**: assume people acted reasonably given the information, tooling, and incentives available. Focus on systemic factors — missing safeguards, unclear ownership, alerting gaps, unsafe defaults, time pressure.
- **Learning over assigning fault**: "human error" is a symptom. Ask why the action was possible, why it wasn't caught, and why detection/mitigation took as long as it did.
- **Timely**: draft within 2–5 business days while memory and data are fresh; SEV1/2 require a written postmortem.
- **Action-oriented**: the output is a small set of owned, tracked improvements — not a document that dies in a wiki.
- **Public by default** inside the company (redact sensitive details); sharing across teams multiplies learning.

## When required

- All SEV1/SEV2 incidents
- Data loss/corruption, security incidents, near-misses with high potential impact
- Any incident where detection or mitigation was notably slow, or a similar incident recurs

## Postmortem template

```
# Postmortem: <title> (<incident-id>)

## Summary
2–3 sentences: what happened, impact, how it was mitigated, current status.

## Impact
- Customer/user impact, affected regions/tenants/features, duration
- Quantified where possible: failed requests, error budget consumed, revenue/support tickets, data loss
- Detection: how and when detected (alert, synthetic, customer report); time to detect, mitigate, resolve

## Timeline (UTC)
HH:MM — event/decision/action (link to dashboards, PRs, messages)
Include: first symptom, first alert, declaration, key findings, mitigations, recovery, resolution.

## Root cause and contributing factors
- Trigger (the change/event that started it)
- Technical causes (e.g. config error, missing timeout, capacity limit)
- Contributing factors (e.g. no canary, alert too slow, runbook outdated, ownership gap, dependency assumption)
- Why safeguards didn't catch it (review, tests, staging, monitoring, quotas)

## What went well / what went poorly / where we got lucky
- Detection, collaboration, rollback speed, communication, tooling
- Gaps in observability, runbooks, process, or ownership
- Near-misses that could have been worse

## Action items
| # | Action | Type (prevent/detect/mitigate) | Owner | Priority | Due | Ticket |
|---|--------|-------------------------------|-------|----------|-----|--------|
| 1 | Add canary + auto-rollback for payments-api | Prevent | @alice | P1 | 2026-01-15 | <link> |
| 2 | Alert on error-budget burn for checkout | Detect | @bob | P1 | 2026-01-10 | <link> |
| 3 | Update runbook for DB failover | Mitigate | @carol | P2 | 2026-01-20 | <link> |

## Appendix
- Relevant logs/metrics queries, screenshots, links, supporting data
```

## Writing the analysis

- **Timeline first, from evidence**: incident channel, decision log, alerts, deploy history, metrics. Note gaps (when detection lagged).
- **Root cause** is usually a combination: trigger + latent conditions. Example: "Deploy changed a timeout default (trigger); staging didn't exercise slow dependency; alert threshold was on averages; rollback runbook was outdated."
- **5 Whys** can help but stop at systemic causes ("why was the unsafe change possible?"), not at "someone forgot."
- Avoid counterfactual fixes like "be more careful" or "add a checklist" as the only action; prefer automation, safe defaults, and detection.
- Quantify impact honestly; if data is unavailable, say so and add a detection/measurement action.

## Action items that actually close

- **Specific and verifiable**: "Add p95 latency alert at 800ms with runbook" not "improve monitoring."
- **Classify** prevent / detect / mitigate; balance across categories (most teams over-invest in prevent-only or detect-only).
- **Owner + due date + ticket** in the normal tracking system; review status in ops/leadership meetings.
- **Limit the list** to a manageable set (e.g. top 3–7); prioritize by risk reduction, not by who spoke loudest.
- **Verify completion** — a merged PR or applied change, not "done" in a meeting.
- **Track recurrence**: did similar incidents happen before? Link prior postmortems and note whether earlier actions were completed.

## Review meeting

1. Share the draft ahead; invite responders, owners of affected systems, and adjacent teams.
2. Walk the timeline and contributing factors; correct facts, not people.
3. Agree on action items, owners, and dates in the meeting; don't leave without owners.
4. Capture disagreements (e.g. whether to invest in prevention vs detection) and escalate if needed.
5. Publish, link from the incident ticket, and add action items to the tracker.

## Anti-patterns

- Blame or naming individuals as root cause.
- A 10-page narrative with no action items, or 30 action items nobody tracks.
- "Update runbook / add monitoring" with no owner or specifics.
- Closing action items without verification or rollback of the fix.
- Skipping postmortems for "minor" incidents that had high near-miss potential.
