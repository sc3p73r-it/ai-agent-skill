# SLOs and Alerting

## SLI, SLO, SLA, error budget

- **SLI** (indicator): a measured ratio, e.g. proportion of requests that succeed (`status < 500`) or are fast (`< 300ms`).
- **SLO** (objective): target for the SLI over a window, e.g. 99.9% of requests over 28 days.
- **SLA**: external contractual commitment (usually looser than internal SLO, with penalties).
- **Error budget**: `1 - SLO`. For 99.9% over 30 days: 0.1% × 30 days ≈ **43m 12s** of allowed bad time (or 0.1% of total requests). 99.95% ≈ 21m 36s; 99% ≈ 7h 12m.

Good SLIs are user-centric, measurable from existing telemetry, and expressed as good events / valid events:

```
availability = successful_requests / valid_requests
latency      = requests_faster_than_300ms / valid_requests
```

Exclude health checks and client errors (4xx) from valid events where appropriate; define the window and exclusions explicitly.

## Alerting philosophy

1. **Page on symptoms** that mean users are hurting or will be soon (high error rate, high latency, SLO burn). These are urgent and actionable.
2. **Ticket/dashboard on causes** that are not immediately user-impacting (disk 70% full, high CPU, single pod restart, cert expiring in 20 days).
3. Every page needs: owner, severity, runbook link, and a clear first action. If nobody would act at 3am, it shouldn't page.
4. Prefer multi-window **burn-rate alerts** over static thresholds — they fire fast for severe outages and slowly for mild ones.

## Burn-rate alerts

Burn rate = `error_rate / (1 - SLO)`. Burn rate 1 uses the budget in exactly the SLO window; burn rate 14.4 exhausts a 30-day budget in ~2 days.

For a 99.9% SLO (0.1% budget), a common multi-window scheme (Google SRE workbook):

| Severity | Long window | Short window | Burn rate | Budget consumed |
| --- | --- | --- | --- | --- |
| Page | 1h | 5m | 14.4× | 2% in 1h |
| Page | 6h | 30m | 6× | 5% in 6h |
| Ticket | 1d | 2h | 1× | 10% in 1d |
| Ticket | 3d | 6h | 1× | 10% in 3d |

Both windows must exceed the threshold (long window detects, short window confirms it's still burning). Implement with recording rules for error ratios over each window.

```yaml
- alert: CheckoutErrorBudgetBurnFast
  expr: |
    slo:checkout_errors:ratio1h > (14.4 * 0.001)
    and
    slo:checkout_errors:ratio5m > (14.4 * 0.001)
  for: 2m
  labels: { severity: page, team: checkout }
  annotations:
    summary: "Checkout burning error budget 14.4x (99.9% SLO)"
    runbook_url: "https://runbooks.example.com/checkout/error-budget-burn"
```

## Alertmanager

```yaml
route:
  receiver: default
  group_by: [alertname, cluster, service]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers: [severity="page"]
      receiver: pagerduty
      continue: false
    - matchers: [team="checkout"]
      receiver: checkout-slack
receivers:
  - name: pagerduty
    pagerduty_configs:
      - routing_key: <secret>
        send_resolved: true
  - name: checkout-slack
    slack_configs:
      - channel: "#checkout-alerts"
  - name: default
    slack_configs:
      - channel: "#alerts"
inhibit_rules:
  - source_matchers: [severity="page"]
    target_matchers: [severity="warning"]
    equal: [alertname, service, cluster]
```

- `group_by` collapses related alerts into one notification; `group_wait`/`group_interval`/`repeat_interval` control timing.
- `inhibit_rules` silence lower-severity alerts when a related page is firing (e.g. target down suppresses high-latency alerts for the same target).
- Silences are for planned maintenance or known issues — always with an expiry and reason.
- Route by `team`/`service` labels so alerts reach the right on-call; keep a default receiver for unowned alerts.

## Writing good alerts

- Name the **symptom** and scope: `CheckoutHighErrorRate`, `ApiP99LatencyHigh`, not `HighCPU`.
- Add `for:` long enough to avoid flapping but short enough to catch real issues (often 2–10m with burn-rate alerts).
- Annotations: `summary` (what is wrong, current value), `description` (impact), `runbook_url`, `dashboard_url`.
- Use `keep_firing_for` (Prometheus) / Alertmanager grouping to avoid resolving too early.
- Alert on ratios/rates, not raw counters; set thresholds based on SLO or measured baseline.
- Review alerts after every incident: did the right alert fire first? Which alerts were ignored? Delete noisy ones.

## Error-budget policy

Define what happens when the budget is exhausted: freeze risky releases, prioritize reliability work, require SLO review. This turns SLOs from dashboards into decisions.

## On-call hygiene

- Clear escalation path and primary/secondary rotation; handoff notes with ongoing incidents and watch items.
- Runbooks linked from every alert; dashboards linked from runbooks.
- Post-incident action items include observability gaps (missing metric, noisy alert, missing runbook).
