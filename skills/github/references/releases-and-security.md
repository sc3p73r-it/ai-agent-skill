# Releases and Security

## Releases

```bash
git tag -a v1.4.0 -m "v1.4.0"
git push origin v1.4.0
gh release create v1.4.0 --generate-notes --title "v1.4.0"
```

- Use semantic versioning: `MAJOR.MINOR.PATCH`; prereleases like `v2.0.0-rc.1` with `--prerelease`.
- Generate notes from merged PRs/labels, then edit for user-facing highlights, breaking changes, and upgrade steps.
- Attach build artifacts/checksums; publish container images to GHCR with provenance where possible.
- Published tags are immutable: never move/reuse them; ship a patch release instead.
- Automate with release-please / semantic-release / changesets if the team already uses one — don't hand-roll conflicting schemes.
- Tag protection/rulesets prevent deletion or force-move of release tags.

## Packages (GHCR)

```bash
echo "$GITHUB_TOKEN" | docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin
docker tag app ghcr.io/org/app:1.4.0
docker push ghcr.io/org/app:1.4.0
```

In Actions, `permissions: packages: write` plus `GITHUB_TOKEN` is enough; scope package visibility and link the package to the repo.

## Repository security features

| Feature | Purpose |
| --- | --- |
| Secret scanning + push protection | Detect/block committed credentials; enable org-wide |
| Dependabot alerts | Vulnerability alerts for dependencies |
| Dependabot security updates | Automated PRs to patch vulnerable deps |
| Dependabot version updates | Routine dependency bumps via `dependabot.yml` |
| Code scanning (CodeQL) | Static analysis on PRs/schedule; results as code scanning alerts |
| Dependency review action | Blocks PRs introducing vulnerable/high-risk deps |
| Security advisories | Private coordination and CVE issuance for your repo |
| Audit log / org policies | Track access and configuration changes |

`dependabot.yml` example:

```yaml
version: 2
updates:
  - package-ecosystem: npm
    directory: "/"
    schedule: { interval: weekly }
    open-pull-requests-limit: 5
    groups:
      dev-dependencies:
        dependency-type: development
  - package-ecosystem: github-actions
    directory: "/"
    schedule: { interval: weekly }
```

## Credentials and access

- Prefer **GitHub Apps** or the built-in `GITHUB_TOKEN` over PATs; PATs are user-scoped, long-lived, and easy to over-grant.
- Set PAT expiration and minimum scopes; rotate on suspicion. Classic PATs vs fine-grained PATs: use fine-grained with repo-specific permissions.
- Use deploy keys per repo for narrow SSH access; prefer short-lived credentials where supported.
- Require 2FA org-wide; review outside collaborators and org roles regularly.
- SSH commit signing / vigilant mode if the org requires verified commits.
- Store automation secrets in Actions secrets/environments or a secret manager — never in code, logs, or artifacts.

## Branch and tag rulesets

- Rulesets can require: pull request before merge, approvals, status checks, linear history, signed commits, no force pushes/deletions, and specific bypass actors.
- Layer org-level rulesets (baseline) with repo-level ones (stricter).
- Protect release tags (`v*`) against deletion/update.
- Environments add deployment gates: required reviewers, wait timers, and branch restrictions for secrets.

## Incident: leaked credential

1. **Rotate/revoke** the credential first — assume it's compromised.
2. Remove it from the current tree and, if needed, purge history (history rewriting is disruptive; coordinate).
3. Check audit logs/usage for abuse; review recent workflow runs and package pushes.
4. Add prevention: secret scanning/push protection, pre-commit hooks (gitleaks), least-privilege tokens.
