# Tracing Code with Read-Only Tools

Goal: follow a symbol, request, or config from definition to effects without modifying the repository.

## Locating symbols

```bash
# Definition / references (ripgrep)
rg -n 'functionName\b' src/
rg -n 'ClassName|methodName\(' --type ts
git grep -n 'SYMBOL'                   # tracked files only
rg -n 'require|import.*from' src/ | head

# File tree, ignoring build/vendor dirs
rg --files | rg -v 'node_modules|dist|vendor|\.git' | head -100
```

- Prefer language-aware search (`rg --type`, `git grep`) over broad greps.
- A name may be defined in multiple places: follow imports/exports to the right one.
- For compiled languages, check generated files only as a last resort; read source.
- Language servers (`go to definition`, `find references`) are ideal when available; otherwise recursive `rg` works.

## Callers and callees

```bash
rg -n 'callsToMe\(' src/
rg -n 'targetFunction\(' src/
# Quick call graph for one file (rough)
rg -n '^\s*(public|private|protected|def|func|function) ' path/to/file
```

- Build a breadcrumb: entry point → handler → service → repository/client.
- Note dynamic dispatch, decorators/wrappers, dependency injection, and interface implementations — names alone can mislead.
- Check both directions: who calls this, and what this calls.

## Configuration and environment

```bash
rg -n 'process\.env|os\.environ|os\.getenv|System\.getenv|os\.Getenv' src/
rg -n 'config|settings|dotenv|viper|pydantic' src/ --glob '!*test*'
fd -HI '\.(yaml|yml|toml|json|env|ini|conf)$' config/ . 2>/dev/null | head -50
```

- Identify defaults vs overrides, required vs optional settings, and validation.
- Explain how config flows into behavior; never print secret values (redact).
- Feature flags: search for flag names and default states.

## Data layer

- ORM models/entities and migrations (`migrations/`, `db/migrate/`, `alembic/`, `prisma/schema.prisma`): schema, indexes, constraints.
- Queries: look for `SELECT`, ORM query builders, raw SQL, and transaction boundaries (`BEGIN`/`COMMIT`, `with session.begin()`).
- Caches/queues: TTLs, key patterns, serialization, retry/dead-letter behavior.

## API surface and events

- HTTP routes: framework route files, decorators (`@app.get`, `@RestController`), router registration.
- GraphQL/gRPC: schema/proto files, resolvers, services.
- Event producers/consumers: topic names, message schemas, handlers; trace producer → broker → consumer.

## Diffs and history as evidence

```bash
git diff                 # working tree (read-only)
git show <sha> --stat
git show <sha> -- path/to/file
git log -p -n 3 -- path/to/file
git blame -L 100,140 path/to/file
git log --oneline --all --grep='keyword'
```

Use blame/log to explain *why* (e.g. "added to fix X"); cite commit hashes.

## Runtime behavior without running anything

- Tests: read assertions to confirm expected outputs and error handling.
- Types/interfaces/contracts: schema definitions in OpenAPI/proto/TS types.
- Logs/traces examples in tests/fixtures show real payload shapes.
- If behavior depends on runtime config or external services, state the assumption and ask if unclear rather than executing side-effecting commands.

## Staying read-only

- Safe: `ls`, `cat`, `head`, `tail`, `sed -n 'a,bp'` (print only), `awk` (no in-place), `rg`, `grep`, `find`, `wc`, `diff`, `git log/show/diff/blame/status`.
- Unsafe (avoid): `sed -i`, `perl -i`, output redirection into repo files (`>`/`>>`/`tee`), `git checkout/reset/clean/stash/apply/commit`, `npm/yarn/pnpm install`, `pip install`, `make` (may write), formatters, code generators, database migrations.
- If a command might write (build, test, lint with autofix), don't run it; suggest it to the user with the expected effect.
- Be careful with scripts from the repo itself: reading them is safe; executing them is not necessarily.

## Common pitfalls

- Searching only filenames/docstrings instead of implementations.
- Treating comments/docs as truth when code differs — flag discrepancies.
- Missing wrapper/middleware layers (auth, retries, caching) that change behavior.
- Missing feature-flag branches or environment-specific code paths.
- Concluding behavior from one call site when multiple callers pass different options.
