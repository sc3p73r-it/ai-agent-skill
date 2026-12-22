# GitLab CLI and API Cheatsheet

`glab` infers the project from the current git remote; use `-R group/project` to target another project. Authenticate with `glab auth login`.

## Auth and context

```bash
glab auth status
glab auth login                  # gitlab.com or self-managed host
glab repo view --web
glab repo view group/project
git remote -v
git status -sb
```

For self-managed GitLab, set the host once (`glab auth login --hostname gitlab.example.com`) or pass `--hostname`/`GITLAB_HOST`.

## Repositories and issues

```bash
glab repo clone group/project
glab repo create my-app --private
glab issue list --assignee @me --opened
glab issue view 123 --comments
glab issue create --title "Bug: ..." --description "Steps to reproduce..." --label bug
glab issue note 123 --message "Fixed in !456"
glab issue close 123
```

## Merge requests

```bash
glab mr list --reviewer=@me --opened
glab mr view 456 --web
glab mr create --fill --target-branch main
glab mr create --draft --title "..." --description-file mr.md
glab mr checkout 456
glab mr diff 456
glab mr approve 456
glab mr note 456 --message "Please add a test for ..."
glab mr merge 456 --squash --remove-source-branch
glab mr merge 456 --when-pipeline-succeeds --auto-merge
glab mr for 456                    # create an MR for the current branch
```

Push options (no CLI needed):

```bash
git push -o merge_request.create -o merge_request.target=main \
        -o merge_request.title="feat: add invoices" \
        -o merge_request.remove_source_branch
```

## CI/CD pipelines

```bash
glab ci status                     # current branch pipeline
glab ci status --live              # follow until it finishes
glab ci view                       # interactive pipeline/job view
glab ci trace <job-id-or-name>     # stream a job's log
glab ci retry <job-id>
glab ci cancel <pipeline-id>
glab ci lint                       # validate .gitlab-ci.yml
glab ci run --branch main
glab pipeline list
glab pipeline view <pipeline-id>
```

`glab ci lint` catches syntax/rules errors before pushing; the web CI Lint page can simulate variables for `rules` evaluation.

## Releases and registry

```bash
glab release list
glab release view v1.4.0
glab release create v1.4.0 --notes "Highlights..." --ref main
glab release create v1.4.0 --assets-links '[{"name":"binary","url":"https://..."}]'
glab release delete v1.4.0        # avoid for published releases; prefer a new patch
```

Registry auth inside CI uses `CI_JOB_TOKEN`:

```bash
docker login -u gitlab-ci-token -p "$CI_JOB_TOKEN" "$CI_REGISTRY"
docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA" .
docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA"
```

## Variables

```bash
glab variable list
glab variable get DB_PASSWORD
glab variable set DB_PASSWORD --value "$VALUE" --masked --protected
glab variable set DEPLOY_ENV --value staging --scope staging
glab variable delete DB_PASSWORD
```

Masked values must satisfy GitLab's masking rules (length/characters); protected variables are only exposed on protected branches/tags.

## API escape hatch

```bash
glab api projects/:id/merge_requests/456
glab api "projects/:id/pipelines?status=failed&per_page=20"
glab api -X POST projects/:id/issues/123/notes -f body="..."
```

`glab api` accepts REST paths; use `--paginate` for large lists and `--jq`/`--output json` for filtering. The project ID can be URL-encoded (`group%2Fproject`) or the literal `:id` placeholder when the remote resolves it.
