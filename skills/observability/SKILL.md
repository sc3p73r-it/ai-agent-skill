---
name: observability
description: Use when instrumenting services or designing monitoring, logging, tracing, dashboards, alerts, or SLOs, including Prometheus/PromQL, Grafana, Alertmanager, OpenTelemetry, and log or trace analysis.
---

# Observability

## When to use

- Instrumenting an application or infrastructure component (metrics, logs, traces)
- Writing or reviewing PromQL queries, recording rules, or alerting rules
- Designing SLIs/SLOs, error budgets, and paging policies
- Building Grafana dashboards or log/trace queries for debugging
- Reducing alert noise, cardinality, or observability cost
- Debugging "is it slow / down / flaky" with evidence instead of guesses

## Pillars and what each answers

| Signal | Answers | Typical tools |
| --- | --- | --- |
| Metrics | Is it happening? How much/how fast? Trends, alerting | Prometheus, Grafana, CloudWatch, OTel metrics |
| Logs | What exactly happened in this instance? | Loki, Elasticsearch/OpenSearch, CloudWatch Logs |
| Traces | Where in the request path is time spent? | Tempo, Jaeger, X-Ray, OTel traces |
| Events/changes | What changed right before? | Deploys, CI/CD, audit logs, Kubernetes events |

Golden signals for services: **latency, traffic, errors, saturation**. For resources: **utilization, saturation, errors** (USE). For request-driven services: **rate, errors, duration** (RED).

## Default workflow

1. **Start from user impact**: define the symptom (latency, errors, availability, saturation) before choosing a metric.
2. **Instrument at the boundary**: request metrics (rate/errors/duration) with low-cardinality labels (service, route, status class, method); resource metrics for dependencies; structured logs with request IDs; traces with context propagation.
3. **Add SLOs** for critical user journeys; alert on **error-budget burn** (symptom), not every CPU spike (cause).
4. **Dashboards**: top row = golden signals and SLO status; drill down into per-route, per-pod, and dependency panels; link to logs/traces.
5. **Alerts**: every page must be actionable, urgent, and have a runbook URL. Causes go to tickets/dashboards unless they are leading indicators of imminent impact.
6. **Verify with a real question**: "Why is checkout slow right now?" should be answerable from dashboard → trace → logs without guessing.

## Guardrails

- **Cardinality kills Prometheus**: never put user IDs, emails, raw URLs, request IDs, trace IDs, or unbounded error strings in labels. Put those in logs/traces. Watch `scrape_samples_scraped` and series counts.
- **Alert on symptoms** users feel; use cause-based alerts sparingly (disk filling, cert expiry, error-budget burn).
- **Every alert needs a runbook** and clear ownership. Delete or demote alerts nobody acts on — alert fatigue causes missed pages.
- **Don't log secrets or PII**; redact at the collector/app, set retention, and restrict log access.
- **Sampling**: traces usually need sampling (tail-based for errors/latency); logs may need level/sampling policies at high volume.
- **High-cardinality labels in PromQL** break aggregation and memory; use `sum by (...)` with the smallest useful label set.
- **Time ranges and staleness matter**: `rate()` needs at least two samples in the range; use a range ≥ 4× scrape interval. Counters can reset.
- **Dashboards are code**: provision them via files/Jsonnet/Terraform so they're reviewed and reproducible.
- **Cost control**: metrics retention, log volume, trace sampling, and label hygiene are ongoing; monitor your observability bill too.

## References

- `references/promql-and-metrics.md` — metric types, PromQL patterns, recording/alerting rules, cardinality
- `references/logs-and-traces.md` — structured logging, query patterns, tracing/OpenTelemetry, correlation
- `references/slo-and-alerting.md` — SLI/SLO/error budgets, burn-rate alerts, Alertmanager routing
- `references/dashboards-and-tooling.md` — dashboard design, Grafana as code, common stack layouts
