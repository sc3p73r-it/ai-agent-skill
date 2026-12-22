# Logs and Traces

## Structured logging

- Emit **JSON** (or key=value) to stdout/stderr; let the platform collect it. Avoid local files in containers.
- One event per line with stable fields: `timestamp` (ISO-8601 UTC), `level`, `service`, `message`, `trace_id`, `span_id`, `request_id`, `user_id` (hashed/opaque if PII), `method`, `path`, `status`, `duration_ms`, `error`.
- Use levels deliberately: `DEBUG` (off in prod by default), `INFO` (state changes, startup, key business events), `WARN` (recoverable anomalies), `ERROR` (request/operation failed, actionable). Avoid logging and returning errors twice.
- **Never log secrets, tokens, passwords, full card numbers, or PII**; redact centrally at the app/collector and restrict log access.
- Don't log per-request at INFO in high-QPS services without sampling — cost and noise explode.
- Include `trace_id`/`span_id` from the active trace context so logs and traces link both ways.

## Query patterns

**CloudWatch Logs Insights**

```
fields @timestamp, @message
| filter @message like /ERROR/ or status >= 500
| sort @timestamp desc
| limit 50
```

```
fields @timestamp, level, service, trace_id, status, duration_ms, message
| filter service = "payments-api" and duration_ms > 2000
| stats count() as n, avg(duration_ms) by bin(5m)
```

**LogQL (Loki)**

```logql
{app="payments-api"} |= "error" | json | status >= 500
{namespace="prod"} |~ "timeout|deadline exceeded" | line_format "{{.message}}"
sum by (level) (count_over_time({app="payments-api"}[5m]))
```

**Elasticsearch/Kibana (KQL/Lucene)**

```
service: "payments-api" and status: [500 TO 599] and not path: "/healthz"
```

- Filter by time window, service, and correlation ID first; avoid regex across all logs.
- Aggregate before reading raw lines: counts by error type, status, pod, or version reveal scope quickly.

## Log pipeline architecture

- Agents: Fluent Bit, Vector, Grafana Alloy, OTel Collector (DaemonSet on Kubernetes) or cloud-native shipping (CloudWatch agent, Cloud Logging).
- Backends: Loki (label-based, cheap, pairs with Grafana), Elasticsearch/OpenSearch (full-text), CloudWatch Logs, Datadog/Splunk.
- Set **retention** explicitly per index/stream (e.g. 7–30 days hot, archive to S3 for compliance); review cost regularly.
- Add resource attributes (cluster, namespace, pod, container) at the collector, not by hand in each app.

## Tracing and OpenTelemetry

- **Spans** have a name, start/end time, attributes, events, status, and parent span; a **trace** is the tree of spans across services for one request.
- Propagate context across HTTP/gRPC/queues using W3C `traceparent`/`tracestate` (or B3). Without propagation you get disconnected single-service spans.
- Instrument at service boundaries and key dependencies (HTTP client, DB, cache, queue produce/consume); don't hand-instrument every function.
- OpenTelemetry SDKs (auto-instrumentation agents for Java/Node/Python/Go) → OTLP → **OTel Collector** → backend (Tempo, Jaeger, X-Ray, vendor). The collector handles batching, retries, tail sampling, redaction, and fan-out.
- **Sampling**: head sampling (percentage at start) is cheap but misses rare errors; tail sampling at the collector keeps all errors/slow traces and a fraction of normal ones.
- Trace attributes: `service.name`, `deployment.environment`, `http.method`, `http.route`, `http.status_code`, `db.system`, `db.statement` (sanitized), `rpc.service`. Avoid high-cardinality values as metric labels; span attributes are fine.
- Link traces to logs (trace ID) and metrics (exemplars) so you can pivot between pillars.

## Debugging a slow request with the pillars

1. **Metrics**: error ratio/latency panel shows which service/route and when it started (correlate with deploy markers).
2. **Traces**: filter slow/error traces for that route; inspect the waterfall to find the slow span (DB, external API, queue wait, GC/CPU).
3. **Logs**: pull logs by `trace_id` for the slow trace; look for retries, timeouts, connection pool exhaustion, errors.
4. **Change correlation**: deploy/config changes, traffic shift, dependency status page, certificate/credential expiry.
5. **Verify fix** with the same trace/metric, then add a dashboard link or alert if the failure mode was new.

## Common pitfalls

- Unstructured logs with no request ID → impossible correlation across services.
- Logging full request bodies/responses → PII/secret leaks and huge cost.
- Trace context dropped at async boundaries (queue consumers, cron jobs, goroutines without context) → broken traces.
- Collecting 100% traces in production → storage cost; sample.
- High-cardinality log labels in Loki (`user_id`, `trace_id`) → index explosion; keep them in the log line, not labels.
- Alerting on log error counts without deduplication → alert storms from one root cause.
