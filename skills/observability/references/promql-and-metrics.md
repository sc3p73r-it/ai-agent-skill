# PromQL and Metrics

## Metric types

| Type | Behavior | Example |
| --- | --- | --- |
| Counter | Only increases (resets on restart) | `http_requests_total` |
| Gauge | Can go up/down | `node_memory_MemAvailable_bytes`, `up` |
| Histogram | Bucketed observations + `_sum` + `_count`; aggregatable quantiles | `http_request_duration_seconds_bucket` |
| Summary | Client-side quantiles; cannot aggregate across instances | `request_duration_seconds{quantile="0.95"}` |

Histograms are preferred for latency you want to aggregate and alert on.

## Core PromQL patterns

```promql
# Per-second rate of requests over 5m (handles counter resets)
sum by (service) (rate(http_requests_total[5m]))

# Error ratio
sum(rate(http_requests_total{status=~"5.."}[5m]))
  / sum(rate(http_requests_total[5m]))

# p95 latency from a histogram (aggregate buckets by le first)
histogram_quantile(0.95,
  sum by (le, service) (rate(http_request_duration_seconds_bucket[5m])))

# p99 excluding fast cached paths
histogram_quantile(0.99,
  sum by (le) (rate(http_request_duration_seconds_bucket{route!="/healthz"}[5m])))

# Top 5 pods by CPU usage (rate of CPU seconds counter)
topk(5, sum by (pod) (rate(container_cpu_usage_seconds_total[5m])))

# Memory usage ratio per node
1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes

# Saturation: filesystem usage
1 - node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} / node_filesystem_size_bytes{fstype!~"tmpfs|overlay"}

# Target down (alert on up == 0)
up{job="api"} == 0

# Missing metrics (staleness / no series)
absent(up{job="api"})
```

## Functions and gotchas

- `rate()` per second over a range; use range ≥ 4× scrape interval. `irate()` uses the last two samples — spiky, avoid for alerts.
- `increase()` extrapolates over the range; results can be fractional. Don't use `rate()` on gauges.
- `histogram_quantile(φ, ...)` must receive buckets aggregated by `le`; mixing instances is fine if `le` is preserved. Quantiles are approximate; bucket boundaries matter for accuracy.
- `sum by (label)` keeps listed labels; `without` drops them. Drop `pod`/`instance` when you want service-level views.
- `by (le)` is required before `histogram_quantile`; don't `sum` across `le`.
- `offset 1w` compares with last week; `delta()`/`deriv()` for gauges; `predict_linear()` for "when will disk fill".
- `for:` in alert rules avoids firing on brief spikes; align with the metric's range window.
- `topk`/`bottomk` before aggregation limits series; don't use them for recording rules meant to feed alerts.

## Recording rules

Precompute expensive or frequently reused expressions; name them `level:metric:operation`:

```yaml
groups:
  - name: api.rules
    interval: 30s
    rules:
      - record: service:http_requests:rate5m
        expr: sum by (service) (rate(http_requests_total[5m]))
      - record: service:http_errors:ratio5m
        expr: |
          sum by (service) (rate(http_requests_total{status=~"5.."}[5m]))
          / sum by (service) (rate(http_requests_total[5m]))
      - alert: ApiHighErrorBudgetBurn
        expr: service:http_errors:ratio5m{service="api"} > 0.05
        for: 10m
        labels: { severity: page, team: payments }
        annotations:
          summary: "API error ratio >5% for 10m"
          runbook_url: "https://runbooks.example.com/api-errors"
```

Recording rules live in Prometheus rule files (or `PrometheusRule` CRDs with the Prometheus Operator); reload via `/-/reload` or the operator.

## Scrape and relabeling

- `scrape_interval` (default 15–60s), `scrape_timeout`, `honor_labels`, `metrics_path`, `scheme`.
- `metric_relabel_configs` can drop high-cardinality/unused labels or metrics **before** ingestion (saves memory); `relabel_configs` applies to target discovery.
- Use `sample_limit`/`target_limit` to protect Prometheus from runaway series counts.
- Check health: `up`, `scrape_duration_seconds`, `scrape_samples_scraped`, `scrape_series_added`, and the Prometheus `/tsdb-status` / runtime pages.

## Cardinality and cost

- Every unique label combination is a separate time series. Avoid unbounded labels (user/request/trace IDs, raw paths, full error messages).
- Normalize routes (`/users/:id`, not `/users/12345`), bucket status (`2xx`/`4xx`/`5xx` or a small set), and cap label values.
- Monitor series count and ingestion rate; high cardinality is the #1 cause of Prometheus OOM and slow queries.
- Long-term retention: remote write to Thanos/Mimir/AMP or similar; downsampling and retention policies.

## Useful exporters / metrics sources

- `node_exporter` for host metrics, `kube-state-metrics` for Kubernetes object state, `cAdvisor`/`kubelet` for container metrics, `blackbox_exporter` for probes, `mysqld_exporter`/`postgres_exporter`/`redis_exporter` for dependencies.
- Application metrics via OpenTelemetry/`prom-client`/`client_golang` — expose `/metrics` with consistent `service`/`route`/`status` labels.
