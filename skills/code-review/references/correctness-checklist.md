# Correctness Checklist

## Logic and edge cases

- [ ] Off-by-one errors (loops, pagination, slicing, range ends, batch sizes).
- [ ] Empty/null/undefined inputs; missing map keys; zero values; negative values.
- [ ] Boundary conditions: max lengths, large numbers, unicode/emoji, timezone/UTC vs local, DST.
- [ ] Comparison mistakes (`==` vs `===`, `is` vs `==`, floating point equality, string vs number).
- [ ] Boolean logic errors (inverted conditions, `&&`/`||` precedence, early returns).
- [ ] State mutation/shared references; accidental aliasing; ordering assumptions.
- [ ] Concurrency: races, check-then-act, double-submit, missing locks/atomicity, async without await, unhandled rejections.
- [ ] Idempotency for retried operations (webhooks, queue consumers, payments).
- [ ] Loop termination and retry limits; pagination termination on repeated tokens.

## Error handling and reliability

- [ ] Errors caught and handled or propagated — not swallowed silently, not double-logged.
- [ ] Timeouts on network/DB calls; retries with backoff+jitter only for safe operations.
- [ ] Partial failure: cleanup/rollback, transactional boundaries, idempotent compensation.
- [ ] Resource leaks: files/connections/goroutines/timers/listeners closed on all paths (including errors).
- [ ] Graceful shutdown: in-flight work drained; signals handled.
- [ ] Failure modes degrade safely (circuit breaker, queue backlog, backpressure).
- [ ] Validation of external input at trust boundaries; typed/parsed before use.

## API and contract changes

- [ ] Backwards compatibility for public APIs/events/serialized formats; additive vs breaking changes identified.
- [ ] Consumers updated (clients, SDKs, docs, tests) or deprecation planned.
- [ ] Nullability/optional fields and defaults consistent across producers and consumers.
- [ ] Versioning in place where needed (API version, event schema, migration version).
- [ ] Error status/semantics preserved (HTTP codes, error types, retryability).

## Data and migrations

- [ ] Migrations are reversible or have an explicit forward-only plan; data backfills are batched and resumable.
- [ ] Zero-downtime: expand/contract pattern (add column nullable → backfill → code switch → drop later) rather than breaking renames.
- [ ] Indexes created for new query patterns (and lock impact considered for large tables).
- [ ] Constraints/types/sizes correct; uniqueness enforced at the DB where required.
- [ ] Transaction boundaries and isolation level appropriate; no long-held locks.
- [ ] Old code can run against new schema during deploys (rolling/blue-green), and rollback is safe.
- [ ] Data deletion/retention behavior explicit and compliant.

## Configuration and feature flags

- [ ] New config/env vars have sane defaults and are documented; secret values not hardcoded.
- [ ] Feature flag default state safe (off/on) and kill-switch behavior known.
- [ ] Deployment manifests, CI, and runtime config updated consistently.
- [ ] Behavior consistent across environments; no debug-only shortcuts in prod paths.

## Language and framework specifics

- [ ] JavaScript/TypeScript: strict null checks, floating promises, `any` leakage, React hook deps/state, prototype pollution.
- [ ] Python: mutable default args, exception scope, `async` blocking calls, truthiness of `[]`/`{}`/`0`.
- [ ] Go: ignored errors, goroutine leaks, loop-variable capture, context cancellation, nil map writes.
- [ ] Java/Kotlin: NPE on nullable types, resource try-with-resources, thread-safety of shared state, equals/hashCode.
- [ ] SQL: parameterization, joins fan-out, NULL semantics, `ORDER BY` with `LIMIT` for deterministic pages.
- [ ] Shell/CI: word splitting/quoting, `set -euo pipefail`, exit codes, secrets in logs.

## Verification mindset

- Trace at least one happy path and one failure path through the new code by hand.
- Check whether existing tests cover the changed branches; missing test for a novel edge case is a finding.
- If behavior depends on external systems or runtime config, state that assumption explicitly.
