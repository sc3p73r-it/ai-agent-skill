# Codebase Mapping

How to orient in an unfamiliar repository without changing anything.

## 1. Top-level reconnaissance

```bash
ls -la
git log --oneline -10            # recent work and active areas
git status --short               # uncommitted changes (don't touch them)
find . -maxdepth 2 -type d -not -path './.git*' | sort
```

Read first: `README*`, `CONTRIBUTING*`, `docs/`, `AGENTS.md`/`CLAUDE.md` (if present), architecture docs/ADRs.

## 2. Identify the stack and entry points

| Ecosystem | Manifest / lock files | Typical entry points |
| --- | --- | --- |
| Node/TypeScript | `package.json`, `tsconfig.json`, lock files | `main`/`bin`/`scripts` in package.json, `src/index.*`, `src/server.*`, framework routes |
| Python | `pyproject.toml`, `requirements*.txt`, `setup.py` | `__main__.py`, `app.py`, `wsgi.py`/`asgi.py`, CLI entry points, `if __name__ == "__main__"` |
| Go | `go.mod`, `go.sum` | `cmd/*/main.go`, `internal/`, package `main` |
| Java/Kotlin | `pom.xml`, `build.gradle*`, `settings.gradle*` | `src/main/java/**`, `@SpringBootApplication`, main classes |
| Rust | `Cargo.toml`, workspace members | `src/main.rs`, `src/lib.rs`, `examples/` |
| Ruby | `Gemfile`, `*.gemspec` | `config.ru`, `bin/`, `app/` (Rails), Rake tasks |
| .NET | `*.sln`, `*.csproj` | `Program.cs`, `Startup.cs`, controllers/handlers |
| Shell/infra | `Makefile`, `Dockerfile`, `docker-compose.yml`, `*.tf`, Helm/K8s manifests | `Makefile` targets, `CMD`/`ENTRYPOINT`, CI config |

Look for: build/test scripts, CI configuration (`.github/workflows`, `.gitlab-ci.yml`), Dockerfiles, deployment manifests, config schemas, and feature flags.

## 3. Map the runtime path

1. **Entry point** → router/CLI/consumer/worker registration.
2. **Routes/commands/events** → handlers.
3. **Handlers** → domain/services layer → data access/repositories → external clients.
4. **Cross-cutting**: middleware (auth, logging, tracing), dependency injection/wiring, configuration loading, migrations, background jobs, scheduled tasks.
5. **Boundaries**: queues, databases, caches, third-party APIs, file storage.

For a request/flow explanation, pick one concrete example (e.g. `POST /orders`) and follow it end to end.

## 4. Read tests for intent

- Test names describe expected behavior and edge cases.
- Integration/e2e tests show real wiring and external dependencies; unit tests show invariants.
- Fixtures/factories reveal data shapes.
- Failing or skipped tests can indicate known issues (note them, don't fix).

## 5. Git history as documentation

```bash
git log --follow -- path/to/file              # history of one file
git blame -L 40,80 path/to/file               # why these lines exist
git log -S 'string_or_symbol' --oneline       # when something was introduced/removed
git log --grep='ticket-id' --oneline
git show <commit> --stat
```

Commit messages and PR references often explain *why* code exists — valuable for "why is it written this way?" questions.

## 6. Track scope and avoid edits

- Record the files you read and the questions you can't answer from the code alone.
- Read-only commands only: `ls`, `cat`, `head`, `tail`, `rg`/`grep`, `find`, `git log/show/diff/blame` (no checkout/reset/commit), language servers.
- If inspection requires running the app, describe what you would run and what it would show; let the user choose to execute it.
- Watch for integration/environment assumptions (env vars, secrets, cloud metadata): describe their role, never print secret values.
