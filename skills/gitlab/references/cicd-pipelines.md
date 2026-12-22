# CI/CD Pipelines

## Minimal `.gitlab-ci.yml`

```yaml
stages: [build, test, deploy]

workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
    - if: $CI_COMMIT_TAG

default:
  image: node:22
  cache:
    key:
      files: [package-lock.json]
    paths: [.npm/]

test:
  stage: test
  script:
    - npm ci --cache .npm --prefer-offline
    - npm test -- --reporter=junit --output-file=junit.xml
  artifacts:
    when: always
    reports:
      junit: junit.xml
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

deploy:prod:
  stage: deploy
  environment:
    name: production
    url: https://app.example.com
  resource_group: production          # serialize deploys to this environment
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
  script:
    - ./deploy.sh
```

## Keywords that matter

| Keyword | Purpose |
| --- | --- |
| `stages` | Ordered phases; jobs in the same stage run in parallel |
| `workflow: rules` | Decide whether a pipeline is created at all (prevents duplicate branch/MR pipelines) |
| `rules` | Per-job conditions (`if`, `changes`, `exists`) and `when` (`on_success`, `manual`, `always`, `never`) |
| `needs` | DAG: run a job as soon as its dependencies finish, ignoring stage order |
| `artifacts` | Files passed to later stages / downloadable; `reports: junit` feeds test results |
| `cache` | Reused across pipelines; key on lockfiles; not for correctness |
| `extends` / `include` | Reuse job templates / include other YAML (local, remote, template, component) |
| `image` / `services` | Job container and sidecar services (e.g. postgres, docker:dind) |
| `environment` | Deployment tracking, URLs, protection rules |
| `resource_group` | Serialize jobs that touch the same resource |
| `parallel:matrix` | Fan out combinations of variables |
| `interruptible` | Allow newer pipelines to cancel superseded jobs |
| `id_tokens` | OIDC JWT for keyless cloud auth |

## Rules and pipeline sources

- `$CI_PIPELINE_SOURCE`: `push`, `merge_request_event`, `web`, `schedule`, `pipeline`, `parent_pipeline`, `api`, `trigger`.
- Without `workflow: rules`, a push to a branch with an open MR can create both a branch pipeline and an MR pipeline. Pick one deliberately.
- `changes:` only works reliably in push/MR pipelines; combine with `if:` and remember required checks may never report if paths don't match.
- `when: manual` + `allow_failure: false` makes a job a blocking manual gate; `allow_failure: true` makes it optional.

## Caching vs artifacts

- Cache dependencies (npm, pip, Go modules, Maven) keyed by lockfile; don't cache secrets or build outputs needed for correctness.
- Artifacts pass build outputs and reports between jobs; set `expire_in` and avoid uploading huge directories.
- `dependencies` restricts which artifacts a job downloads; `needs` implies artifact download for those jobs.

## OIDC to AWS (keyless)

```yaml
deploy:prod:
  id_tokens:
    AWS_ID_TOKEN:
      aud: https://gitlab.com
  script:
    - >
      CREDS=$(aws sts assume-role-with-web-identity
      --role-arn "$AWS_ROLE_ARN"
      --role-session-name "gitlab-$CI_PIPELINE_ID"
      --web-identity-token "$AWS_ID_TOKEN"
      --query Credentials --output json)
    - export AWS_ACCESS_KEY_ID=$(echo "$CREDS" | jq -r .AccessKeyId)
    - export AWS_SECRET_ACCESS_KEY=$(echo "$CREDS" | jq -r .SecretAccessKey)
    - export AWS_SESSION_TOKEN=$(echo "$CREDS" | jq -r .SessionToken)
    - ./deploy.sh
```

The IAM role trust policy should restrict the token's `sub` to the project/ref/environment (`project_path:group/project:ref_type:branch:ref:main`, `environment:production`). Prefer this over long-lived AWS keys in CI variables.

## Debugging

```bash
glab ci lint
glab ci status --live
glab ci view
glab ci trace <job>
glab ci retry <job>
glab ci cancel <pipeline>
```

- Read the failing job log fully; check the `rules` evaluation and whether the job even ran.
- `CI_DEBUG_TRACE=true` gives verbose shell tracing but can leak secrets — use only temporarily and never with protected variables.
- Reproduce locally with the same image (`docker run -it <image> sh`) and commands.
- Pipeline editor / CI Lint can simulate refs and variables to explain why a job is or isn't included.

## Reuse and structure

- `include:local`, `include:remote`, `include:template`, and CI/CD components (`include:component`) share pipeline config; pin remote/component versions.
- Parent-child pipelines (`trigger:include`) split large monorepos; child jobs report into the parent pipeline.
- Keep scripts in the repo (`scripts/ci/*.sh`) and call them from jobs so they can be run and tested locally.
