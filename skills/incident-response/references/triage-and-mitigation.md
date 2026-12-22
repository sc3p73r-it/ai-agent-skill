# Triage and Mitigation

## First five minutes

1. **Acknowledge and declare**: state impact in one sentence, assign severity, open channel/bridge, assign IC/comms/scribe if SEV1/SEV2.
2. **Confirm scope**: which services, regions/AZs, environments, customers, and user journeys are affected? When did it start (check metrics/deploy markers)?
3. **Check recent changes first**: deploys, config/feature flags, infra changes, certificate/DNS changes, quota increases, dependency upgrades.
4. **Check dependencies**: cloud provider status, third-party APIs, DB/queue/cache health, DNS, auth/identity provider.
5. **Stop the bleeding**: apply the safest known mitigation (often rollback or flag off). One change at a time; log it.
6. **Start comms**: send first status update with impact, actions, next update time even if cause is unknown.

Don't spend the first 10 minutes reading code or guessing root cause while users are down.

## Blast-radius questions

- All traffic or a subset (one route, tenant, region, version, pod)?
- Error type: 5xx, timeouts, latency, data incorrect/stale, auth failures, total unreachability?
- Started suddenly at a deploy time, or gradually (resource leak, disk, traffic growth, cert expiry)?
- Recent changes in the last 24–72h, including "unrelated" teams and infrastructure?
- Is the system making it worse (retry storms, queue backlog, cascading failures, thundering herd after restart)?

## Recent-change checklist

| Change | Where to look | Typical mitigation |
| --- | --- | --- |
| App deploy | CI/CD history, GitOps sync status, pod image tags/versions | Roll back to previous version/revision |
| Config / feature flag | ConfigMap/Secret changes, flag system audit log, Terraform plan history | Revert flag/config; roll back change |
| Infrastructure | Terraform/CloudFormation applies, node rolls, cluster upgrades | Roll back if possible; stabilize capacity |
| Certificate / DNS | Expiry monitors, DNS provider changes, ACM/Let's Encrypt logs | Renew/restore previous record |
| Quota / limits | Cloud quotas, rate limits, resource quotas, connection pools | Raise quota/limit or shed load |
| Dependency | Vendor status page, dependency dashboards, error logs | Failover, degrade gracefully, circuit breaker |
| Traffic pattern | Request rate, bot/scrape traffic, retry storm | Rate limit, WAF, scale, disable retries |

## Mitigation playbook (safest first)

1. **Roll back / revert** the last deploy or config change (GitOps revert, `kubectl rollout undo`, flag off).
2. **Disable or degrade** non-critical features to protect the core path (feature flags, load shedding, read-only mode, queue pause).
3. **Fail over** to another AZ/region/instance/leader if replication allows (watch for split-brain and data divergence).
4. **Scale out** stateless tiers or add capacity; fix resource limits/requests; beware thundering herds.
5. **Drain / isolate** unhealthy nodes, pods, or tenants; remove bad endpoints from load balancer.
6. **Rate limit / block** abusive or runaway traffic at the edge.
7. **Restart** a stuck component only after capturing evidence and confirming it won't amplify load.
8. **Escalate** to vendor support/specialists with logs, timestamps, resource IDs, and what you've tried.

If a mitigation doesn't help, revert it before trying the next change so the system state stays understood.

## Evidence to capture before/while mitigating

- UTC timestamps of first symptom, declaration, each action, and recovery.
- Dashboards/metrics screenshots or queries (error rate, latency, saturation, traffic).
- Relevant logs with correlation IDs (don't dump PII/secrets into the incident channel).
- Deploy/change timeline, alert history, Kubernetes events, cloud provider events/health.
- For crashes: pod/node `describe`, exit codes, previous logs; for resource issues: `top`, `df`, OOM messages.
- Customer impact data: affected requests, tenants, regions, failed transactions.

## Common patterns and first moves

| Pattern | First moves |
| --- | --- |
| Errors spike right after deploy | Roll back immediately; verify; then inspect diff |
| One AZ/region failing | Fail over/drain; check cloud status; verify capacity in surviving zones |
| Dependency timeout cascade | Enable circuit breaker/degrade; raise timeouts only with care; contact vendor; shed load |
| Database saturation (CPU/connections/locks) | Kill runaway queries if safe, reduce app concurrency, failover to replica if applicable, scale |
| Disk full / inode exhaustion | Free space safely (rotate/truncate logs, delete old images), scale volume, fix retention |
| Auth failures / cert expiry | Renew/reload certs or keys; verify clock skew; check IdP status |
| Retry storm / thundering herd | Add jitter/backoff, rate limit, pause clients, scale if capacity allows |
| Data corruption / bad migration | Stop writes, snapshot/backup, restore or repair with explicit approval, preserve evidence |

## Decision log

Keep a running log in the incident channel/document:

```
HH:MM UTC — <decision/action> — owner — result/observation
HH:MM UTC — Rolled back payments-api to v1.4.1 (prior: v1.4.2) — @alice — errors dropping from 40% to 8%
```

The decision log is the backbone of the postmortem timeline.
