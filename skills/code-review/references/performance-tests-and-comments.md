# Performance, Tests, and Comments

## Performance review

- [ ] **Database**: N+1 queries (loop over ORM calls), missing indexes for new filters/sorts/joins, `SELECT *` on large tables, unbounded result sets without pagination, expensive `COUNT(*)` on large tables.
- [ ] **Algorithmic complexity**: nested loops over large collections, repeated linear scans (`includes`/`in` inside loops), sorting/recomputing invariants inside loops, string concatenation in loops.
- [ ] **I/O and network**: serial awaits where calls are independent (use `Promise.all`/`errgroup` with limits), chatty APIs, missing caching for hot/expensive reads with invalidation strategy, large payloads/responses.
- [ ] **Memory**: loading whole files/datasets into memory, unbounded caches/buffers/queues, leaks from listeners/timers/large closures.
- [ ] **Concurrency**: unbounded parallelism, thread pool starvation, blocking calls on event loop/async runtime, lock contention.
- [ ] **Frontend**: bundle-size additions (heavy deps, moment/lodash full imports), render loops/waterfalls, unbounded lists without virtualization, main-thread blocking.
- [ ] **Scalability assumptions**: behavior at 10× traffic/data; hot partitions/keys; rate limits and quotas on external services.
- [ ] **Cost**: cloud resources created/unbounded (EKS nodes, NAT traffic, log volume), expensive metrics labels (cardinality), chatty external API calls.

Don't flag micro-optimizations without evidence of a hot path; prioritize issues that matter at expected scale.

## Test quality

- [ ] New behavior has tests at the right level (unit for logic, integration for wiring/DB/API, e2e for critical flows).
- [ ] Tests assert observable behavior, not implementation details (avoid brittle mocks of internals).
- [ ] Edge cases and **failure paths** covered (errors, timeouts, empty input, permissions), not just the happy path.
- [ ] Regression test present for the bug being fixed (fails before, passes after).
- [ ] Tests deterministically deterministic: no sleeps/timing races, fixed clocks/seeds, isolated state, no order dependence.
- [ ] Assertions meaningful (not just "no exception"); no accidental tautologies; no disabled/skipped tests without reason.
- [ ] Test names describe behavior; fixtures/factories are minimal and readable.
- [ ] Migration/backfill scripts tested on realistic data shape; infra changes validated (plan/dry-run/policy checks).

## Maintainability (non-blocking unless severe)

- [ ] Clear naming and structure; functions do one thing; error messages actionable.
- [ ] Duplication is acceptable over premature abstraction; flag only risky copy-paste divergence.
- [ ] Config/constants centralized; magic numbers explained.
- [ ] Docs/comments updated only where code can't express intent; API docs/changelogs when public contract changes.
- [ ] Observability: logs/metrics/traces for new critical paths (with low-cardinality labels, no PII).
- [ ] Rollback story: flags, backwards-compatible deploys, or revert-safe changes.

## Comment templates

**Blocker (bug)**

> **Blocker** — `src/orders/refund.ts:84`: When `refund.amount` exceeds the captured payment, the code subtracts twice (line 79 already decremented `capturedAmount`), so `capturedAmount` goes negative and subsequent refunds overpay. Compute the remaining amount once and clamp at 0. Can you add a test for partial refunds > remaining? (confidence: high)

**High (security)**

> **High** — `api/invoices.go:88`: `tenant_id` comes straight from the query string and is never checked against the caller's tenant, so any authenticated user can read another tenant's invoices (`GET /invoices?tenant_id=<other>`). Scope the query to the tenant in the authenticated context instead of trusting the parameter.

**Medium (performance)**

> **Medium** — `services/report.py:142`: This loops over each project and calls `get_usage()` per project, which is one query per project (N+1). At 500 projects that's 500 round trips per report request. Fetch usage for all project IDs in one grouped query. (expected scale: ~500–2k projects)

**Low / question**

> **Question** — `workers/retry.ts:31`: Is `maxAttempts` intentionally counted from 0? With the current loop `maxAttempts = 3` yields 4 total attempts. If the extra attempt is deliberate, a comment would help; otherwise changing `<=` to `<` fixes it.

**Verified-good note**

> Checked the idempotency path: `dedupeKey` is derived from `payment_id` and checked inside the same transaction, so concurrent retries are covered.

## Severity calibration

| Level | Use for | Blocks merge? |
| --- | --- | --- |
| Blocker | Data loss, security exploit, broken core behavior, unsafe migration | Yes |
| High | Likely bug on common path, auth gap, leak, missing critical test | Yes |
| Medium | Edge-case bug, scale/performance risk, fragile error handling | Usually |
| Low | Maintainability, minor UX/error message | No |
| Nit | Naming, style preferences | No |

When in doubt between two levels, choose the lower one and state the assumption. Don't inflate severity to get attention; don't bury blockers among nits.
