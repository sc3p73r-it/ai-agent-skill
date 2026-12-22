# GitHub CLI Cheatsheet

`gh` infers the repo from the current git remote; pass `-R owner/repo` to target another repo. Authenticate once with `gh auth login`.

## Auth and context

```bash
gh auth status
gh auth login                 # browser or token; choose scopes deliberately
gh repo view --web
gh repo view owner/repo --json name,defaultBranchRef,visibility
git remote -v
git status -sb
```

## Repositories

```bash
gh repo clone owner/repo
gh repo create my-app --private --source=. --push
gh repo fork owner/repo --clone
gh repo edit --enable-issues --enable-wiki=false
gh repo list owner --limit 50
```

## Issues

```bash
gh issue list --assignee @me --state open
gh issue view 123 --comments
gh issue create --title "Bug: ..." --body "Steps to reproduce..." --label bug
gh issue comment 123 --body "Fixed in #456"
gh issue close 123 --reason completed
gh issue edit 123 --add-label priority/high --add-assignee @me
```

## Pull requests

```bash
gh pr list --state open --review-requested @me
gh pr view 456 --web
gh pr create --fill                       # title/body from commits
gh pr create --draft --title "..." --body-file pr.md --base main
gh pr checkout 456
gh pr diff 456
gh pr checks 456 --watch
gh pr review 456 --approve --body "LGTM"
gh pr review 456 --request-changes --body "Please add a test for ..."
gh pr comment 456 --body "Rebased on main"
gh pr merge 456 --squash --delete-branch
gh pr merge 456 --auto --squash           # merge when required checks pass
gh pr status
```

## Actions

```bash
gh workflow list
gh workflow view ci.yml
gh workflow run ci.yml --ref main -f environment=staging
gh run list --workflow=ci.yml --limit 20
gh run view <run-id>
gh run view <run-id> --log-failed         # only failed step logs
gh run watch <run-id>
gh run rerun <run-id> --failed
gh run cancel <run-id>
gh run download <run-id> -n artifact-name
```

## Releases and packages

```bash
gh release list
gh release view v1.2.3
gh release create v1.2.3 --generate-notes --target main
gh release create v1.2.3-rc.1 --prerelease --draft --notes-file notes.md
gh release upload v1.2.3 ./dist/app.tar.gz
gh release delete v1.2.3 --yes             # avoid for published releases; prefer a new patch
```

## API escape hatch

```bash
gh api repos/{owner}/{repo}/pulls/456
gh api repos/{owner}/{repo}/actions/runs --jq '.workflow_runs[0].conclusion'
gh api -X POST repos/{owner}/{repo}/issues/123/comments -f body="..."
gh api graphql -f query='{ viewer { login } }'
```

`gh api --paginate` handles pagination; `--jq` filters JSON. Use the API when a command doesn't exist yet, but prefer first-class commands for readability.

## Useful aliases

```bash
gh alias set prc 'pr create --fill'
gh alias set rv 'pr review --approve'
gh alias list
```
