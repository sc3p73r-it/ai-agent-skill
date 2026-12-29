# Explanation Templates

Choose the shape that matches the question's scope. Keep citations (`path:line`) precise.

## A. Single function or file

```
## What it does
<1–3 sentences>

## How it works
1. <step with `file:line`>
2. ...

## Inputs → outputs
- In: ...
- Out: ...
- Side effects: ...

## Edge cases / gotchas
- ...

## Related
- Callers: `...`
- Tests: `...`
```

For dense code, explain in small chunks (loop, branch, error handling) and quote only the relevant lines.

## B. Module / service / package

```
## Purpose
<role in the system>

## Key files
- `path:file` — responsibility

## Main components
| Component | Responsibility | Key location |
| --- | --- | --- |

## How they interact
<numbered flow or short diagram>

## Configuration & dependencies
- Config/env: ...
- External services: ...

## Tests
- `path:test` — what behavior they cover

## Gotchas
- ...
```

## C. Request or data flow (end-to-end trace)

Pick one concrete example and trace it:

```
## Example
`POST /orders` with body `{...}`

## Flow
1. `src/http/router.ts:42` routes to `OrderController.create`
2. `src/controllers/order.ts:18` validates input via `OrderSchema`
3. `src/services/order.ts:55` opens a transaction, calls `inventory.reserve`, inserts order
4. `src/clients/inventory.ts:23` calls Inventory service (`POST /reserve`)
5. Response mapped to `201` at `src/controllers/order.ts:40`

## Side effects
- DB tables written: `orders`, `order_items`
- Events emitted: `order.created` (queue `orders`)

## Failure handling
- Inventory timeout → 503 at `...`
- DB constraint violation → 409 at `...`

## Where to look next
- Auth middleware: `...`
- Migrations: `...`
```

## D. Architecture / whole codebase

```
## What this system does
<plain-language summary>

## Components
- **API** (`src/api`) — ...
- **Worker** (`src/worker`) — ...
- **Shared lib** (`packages/core`) — ...

## Data and dependencies
- Stores: ...
- External APIs/queues: ...

## Request/data flow
<diagram or bullets>

## Conventions and patterns
- ...

## Where a newcomer should start
- ...
```

Use a Mermaid diagram only when relationships are clearer visually (keep it small and accurate):

```mermaid
flowchart LR
  Client --> API
  API --> Service
  Service --> DB[(Postgres)]
  Service --> Queue[[SQS]]
  Worker --> Queue
  Worker --> Payments
```

## E. Diff / PR explanation

```
## What changed
<1–3 sentences>

## Before → after
- Before: ...
- After: ...

## Files and purpose
- `path` — ...

## Behavior and risk notes
- ...

## Tests
- Added/updated: ... ; not covered: ...
```

Still read-only: describe potential issues; don't apply fixes.

## Worked example (function)

```js
// src/utils/retry.js:1
export async function retry(fn, { attempts = 3, baseDelayMs = 100 } = {}) {
  let lastError;
  for (let i = 0; i < attempts; i++) {
    try { return await fn(); }
    catch (err) {
      lastError = err;
      if (i === attempts - 1) break;
      await new Promise(r => setTimeout(r, baseDelayMs * 2 ** i));
    }
  }
  throw lastError;
}
```

Explanation:

- **What it does**: retries an async function up to `attempts` times with exponential backoff, then rethrows the last error.
- **Flow**: loop from `0` to `attempts - 1` (line 4); returns the first successful result (line 6); on failure stores the error (line 8); stops early on the final attempt (line 9); otherwise waits `baseDelayMs * 2^i` ms (line 10).
- **Edge cases**: `attempts = 0` skips the loop and throws `undefined` (line 13) — callers should pass ≥ 1; only errors thrown by `fn` are retried, not synchronous errors before the await; there is no jitter or retry limit on total elapsed time.
- **Gotchas**: every attempt re-invokes `fn` with no arguments; a non-idempotent `fn` can duplicate side effects.

## Audience adaptation

- **Newcomer**: define domain terms, more "why", less jargon, point to files to open first.
- **Maintainer**: focus on invariants, edge cases, and interactions; skip basics.
- **Executive/high-level**: purpose, flows, dependencies, risks — no code.
