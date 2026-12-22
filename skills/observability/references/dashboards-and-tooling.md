# Dashboards and Tooling

## Dashboard design

A good on-call dashboard answers "is the service healthy, and if not where?" in under 30 seconds:

1. **Top row**: SLO/error budget status, request rate, error ratio, latency (p50/p95/p99). Use stat panels with clear thresholds (green/amber/red based on SLO).
2. **Second row**: saturation (CPU, memory, goroutines/threads, connection pools, queue depth) and dependency health (DB, cache, external APIs).
3. **Drill-downs**: per-route latency/errors, per-pod/instance breakdown, restart counts, deploy annotations.
4. **Links**: runbook, logs (with pre-filled query/filter), traces, deploy history.
5. **Variables**: `$service`, `$env`, `$cluster`, `$route`; default to the most useful view; avoid too many dropdowns.
6. **Units and legends**: milliseconds/seconds, bytes vs bits, rate per second; name series clearly; consistent colors across dashboards.

Avoid: vanity metrics, unlabelled axes, mixing unrelated services, dashboards that only show causes (CPU) and not symptoms, duplicating every panel across 10 dashboards.

Use row repetition/panel repetition by label (Grafana) to scale per-route/per-pod views without manual copies.

## Dashboard as code

- Grafana provisioning: dashboard JSON in Git loaded from a folder via `provisioning/dashboards/*.yaml`; datasources provisioned similarly.
- Tools: Grafana Terraform provider, Grizzly, Jsonnet (grafonnet), or `grafana-foundation-sdk`. Keep dashboards next to the service repo or in a central observability repo reviewed via PR.
- Annotate dashboards with deploys (`argocd`/CI annotations) and incidents to correlate visually.
- Use dashboard links to jump between service overview → dependency → cluster view.

## Common stack layouts

**Kubernetes + Prometheus (self-managed or operator)**

- `kube-prometheus-stack` (Prometheus Operator, Alertmanager, Grafana, node_exporter, kube-state-metrics) or Grafana Alloy/Agent scraping.
- Apps expose `/metrics`; ServiceMonitor/PodMonitor selects targets; PrometheusRules define alerts/recording rules; Alertmanager routes notifications.
- Logs: Loki + Alloy/Fluent Bit; traces: Tempo/OTel Collector; all correlated in Grafana via trace IDs and exemplars.

**AWS-managed**

- CloudWatch metrics/logs/alarms (metric math for ratios, composite alarms to reduce noise), CloudWatch Logs Insights, X-Ray/ADOT for traces, Managed Prometheus/Managed Grafana if using AMP/AMG.
- Watch cost: custom metrics, log ingestion, and high-resolution alarms add up; set log retention explicitly.

**OpenTelemetry-first**

- OTel SDK/auto-instrumentation → OTel Collector (agent DaemonSet + gateway deployment) → one or more backends (Prometheus/Mimir, Loki, Tempo, vendor).
- Collector processors: `batch`, `memory_limiter`, `tail_sampling`, `attributes`/`redaction`, `resource`; exporters per backend.
- Define `service.name`, `deployment.environment`, `service.version` as resource attributes so every signal is consistently labeled.

## Metrics and alert pipeline health

Monitor the monitoring itself:

- Prometheus: `up`, `scrape_duration_seconds`, `scrape_samples_scraped`, TSDB head series, WAL/compaction errors, rule evaluation duration/failures, remote-write lag.
- Alertmanager: notifications failed, alert delivery latency; a dead-man's-switch alert (e.g. `Watchdog` always firing routed to a dead-man receiver) detects a broken alerting pipeline.
- Grafana: datasource health; collector: dropped logs/spans/metrics, queue saturation, retry failures.
- Synthetic checks (blackbox exporter, external probes) for critical endpoints and DNS/TLS expiry, since internal metrics can't detect total cluster loss.

## Cost and retention

- Metrics: control series cardinality, drop unused metrics at scrape time, set retention/downsampling (Thanos/Mimir/AMP).
- Logs: sample high-volume debug logs, set retention per index/stream, archive cold data to object storage.
- Traces: tail sampling keeps errors/slow requests while cutting volume; set backend retention.
- Dashboards: remove unused dashboards and heavy queries; add recording rules for expensive panels.
