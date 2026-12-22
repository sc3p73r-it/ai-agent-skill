# GitHub Actions and CI

## Workflow anatomy

```yaml
name: ci
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        node: [20, 22]
    steps:
      - uses: actions/checkout@<full-sha>
      - uses: actions/setup-node@<full-sha>
        with:
          node-version: ${{ matrix.node }}
          cache: npm
      - run: npm ci
      - run: npm test -- --reporter=junit --output-file=report.xml
      - uses: actions/upload-artifact@<full-sha>
        if: always()
        with:
          name: test-report-${{ matrix.node }}
          path: report.xml
```

- `on`: `push`, `pull_request`, `workflow_dispatch` (manual inputs), `schedule` (cron, UTC), `release`, `workflow_call` (reusable).
- `permissions`: set explicitly; the default token scope varies by org/repo settings. Grant `contents: read` unless writing.
- `concurrency`: cancel superseded runs on the same ref to save minutes.
- `needs`: job dependencies; `if`: conditional execution (`always()`, `failure()`, `success()`).
- `strategy.matrix`: fan out jobs; `include`/`exclude` for variations.
- `environment`: attach protection rules/reviewers and environment-scoped secrets for deploys.

## Triggers and path filters

```yaml
on:
  pull_request:
    paths:
      - "src/**"
      - "package.json"
  push:
    tags: ["v*"]
```

Path filters can leave required checks unreported when a PR doesn't touch the paths — either avoid path filters on required workflows or add a companion "always green" job.

## Caching and artifacts

- `actions/cache` (or setup-* built-in `cache:`) for dependency caches; key on lockfile hash (`hashFiles('**/package-lock.json')`).
- Caches are scoped by branch and evict over time; never cache secrets or build outputs you wouldn't share.
- Artifacts persist files between jobs/runs (`upload-artifact`/`download-artifact`); set `retention-days`.
- Cache is for speed; artifacts are for passing results. Don't rely on cache for correctness.

## OIDC to AWS (no long-lived keys)

```yaml
permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<full-sha>
      - uses: aws-actions/configure-aws-credentials@<full-sha>
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-deploy
          aws-region: us-east-1
      - run: ./deploy.sh
```

The IAM role trust policy should restrict the OIDC `sub` to the repo/branch/environment (e.g. `repo:org/repo:ref:refs/heads/main` or `repo:org/repo:environment:prod`). Avoid storing AWS access keys as repository secrets.

## Reusable workflows and composite actions

- Reusable workflow: `on: workflow_call` in `.github/workflows/reusable.yml`; call with `uses: org/repo/.github/workflows/reusable.yml@main` and `secrets: inherit` only when necessary. Pin to a ref/SHA.
- Composite action: `action.yml` with `runs.using: composite`; good for repeated step sequences.
- Keep workflow logic in scripts under version control for local reproducibility (`act` is approximate, not authoritative).

## Debugging

```bash
gh run list --limit 20
gh run view <run-id>
gh run view <run-id> --log-failed
gh run rerun <run-id> --failed
gh workflow run ci.yml -f key=value
```

- Add `ACTIONS_STEP_DEBUG=true` as a repository secret for verbose step logs (remove when done).
- Reproduce locally with the same commands; check runner image/tool versions when only CI fails.
- Flaky tests: quarantine with a tracking issue; don't silently `continue-on-error` required checks.

## Security checklist

- Pin third-party actions to full commit SHAs; review them before use (especially ones handling tokens/artifacts).
- Least-privilege `permissions:` per workflow/job; never `write-all`.
- Avoid `pull_request_target` + checkout of PR head + execution: that combination gives untrusted code secrets. If you need it, don't run PR code and don't expose secrets.
- Never interpolate untrusted event data directly into `run:` scripts (`${{ github.event.pull_request.title }}`); pass via `env:` and quote.
- Prefer environments with required reviewers for production deploys; scope environment secrets to those jobs.
- Self-hosted runners on public repos are risky (persistent state, network access); isolate/ephemeralize them.
- Keep Actions allowed-list/org policies tight; enable Dependabot for actions and dependency review on PRs.
