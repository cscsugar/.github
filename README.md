# cscsugar/.github

Shared GitHub setup for every repository in the cscsugar organization.

## What's here

| Path | What it does |
| --- | --- |
| `pull_request_template.md` | Default PR description for any repo that doesn't have its own. |
| `.github/ISSUE_TEMPLATE/` | Default bug and change forms. |
| `SECURITY.md` | How to report a security problem. |
| `.github/workflows/node-ci.yml` | Reusable: install, lint, test and build a Node app. |
| `.github/workflows/deploy-s3-cloudfront.yml` | Reusable: publish a folder to S3 and refresh CloudFront. |
| `.github/workflows/deploy-lambda.yml` | Reusable: update a Lambda function's code. |

Default templates only apply while this repository is **public**, and only to
repos that don't have their own file of the same kind.

## Rules for the workflows

- No stored AWS keys, ever. Every AWS step signs in with GitHub OIDC and
  assumes a role that trusts one repo and one GitHub environment
  (`repo:cscsugar/<repo>:environment:<app>-prod`).
- Account IDs, role ARNs, buckets and function names are passed in by the
  caller. Nothing CSC-specific is written in this repo.
- The caller must grant `id-token: write` for the deploy workflows.

## Calling them

```yaml
# In cscsugar/platform: .github/workflows/myapp-deploy-web.yml
on:
  push:
    branches: [main]
    paths: ['apps/myapp/web/**']

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    uses: cscsugar/.github/.github/workflows/deploy-s3-cloudfront.yml@main
    with:
      environment: myapp-prod
      role-arn: arn:aws:iam::<account>:role/<role>
      bucket: <bucket>
      distribution-id: <distribution>
      working-directory: apps/myapp
      source-dir: web
```

```yaml
jobs:
  ci:
    uses: cscsugar/.github/.github/workflows/node-ci.yml@main
    with:
      working-directory: apps/myapp
```
