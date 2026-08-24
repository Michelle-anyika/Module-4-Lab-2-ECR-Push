# ECR Push Lab

Containerizes a minimal Node.js app and automates building/pushing its
Docker image to a private Amazon ECR repository via GitHub Actions,
authenticating with GitHub OIDC only — no AWS access keys stored anywhere.

## What is included

- `server.js` / `package.json` — minimal Express app (`GET /` confirms it's
  running; `GET /health` backs the Docker `HEALTHCHECK`).
- `Dockerfile` — two-stage build: a `deps` stage installs only production
  dependencies (`npm ci --omit=dev`), the runtime stage copies just
  `node_modules` + `server.js` on top of a version-pinned
  `node:20.17-alpine3.20` base, runs as the non-root `node` user, and
  defines a `HEALTHCHECK`.
- `.dockerignore` — excludes `node_modules`, git metadata, workflow files,
  and docs from the build context.
- `.github/workflows/build-push.yml` — triggers on every push, authenticates
  to AWS via OIDC (`aws-actions/configure-aws-credentials`,
  `aws-actions/amazon-ecr-login`), builds with
  `docker/build-push-action`, and pushes two tags.
- `infra/ecr.yaml` — **bonus**: the ECR repository itself, its least-privilege
  IAM role for GitHub Actions, and a matching ECR repository policy, all as
  CloudFormation (deployable via GitSync).
- `infra/diagrams/architecture.md` — diagram-as-code (Mermaid) of the OIDC
  trust chain and push path.

## Image tagging strategy

The lab requires the exact tag format `yourfullname_appname`. Every push
tags the image `anyikamichelle_ecr-push-app` (overwriting the previous
build, since this fixed tag can't be immutable across pushes) **and**
`anyikamichelle_ecr-push-app-<git-sha>` (unique per commit, for traceability
back to the exact build). The ECR repo is intentionally `ImageTagMutability:
MUTABLE` to allow the first tag's reuse; the lifecycle policy expires
untagged (orphaned) images after 1 day and keeps only the last 15
SHA-tagged images so the repo doesn't grow unbounded.

## One-time AWS setup

1. Create a GitHub OIDC identity provider in the account, if one doesn't
   already exist (one provider covers every repo in the account):
   ```bash
   aws iam create-open-id-connect-provider \
     --url https://token.actions.githubusercontent.com \
     --client-id-list sts.amazonaws.com \
     --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1
   ```
2. Deploy `infra/ecr.yaml` (via CloudFormation GitSync — console: **Stacks →
   Create stack → With new resources → Sync from Git**, connect this repo,
   template path `infra/ecr.yaml`) or directly:
   ```bash
   aws cloudformation deploy \
     --template-file infra/ecr.yaml \
     --stack-name ecr-push-lab \
     --parameter-overrides GitHubOrg=Michelle-anyika GitHubRepo=<this-repo-name> \
     --capabilities CAPABILITY_NAMED_IAM
   ```
3. Add repository secrets in GitHub:
   - `AWS_ROLE_ARN` — the stack's `GitHubActionsRoleArn` output
   - `AWS_REGION`
   - `ECR_REPOSITORY` — `ecr-push-app` (or whatever `RepositoryName` was set to)

No `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` secrets are ever created or
used.

## Validation

- Push to any branch → Actions tab shows `build-push.yml` run.
- `aws ecr describe-images --repository-name ecr-push-app` shows both tags
  for the latest push.
- `aws ecr get-repository-policy --repository-name ecr-push-app` shows the
  push-only statement scoped to the GitHub Actions role.

## Security and cost-optimization notes

- **Least privilege, twice over**: the IAM role's own policy *and* the ECR
  repository policy both restrict actions to layer-upload/push operations
  only (no `ecr:*`, no delete/describe-beyond-what's-needed), each scoped to
  this one repository's ARN.
- **Repo-scoped trust**: the OIDC trust condition matches only
  `repo:<org>/<this-repo>:*` — no other repository, even in the same GitHub
  org, can assume this role.
- **Pinned, minimal base image**: `node:20.17-alpine3.20` (not `node:20` or
  `latest`), multi-stage build drops `devDependencies` and any build
  tooling from the final image, non-root `node` user at runtime.
- **Fails securely**: no step uses `continue-on-error` or swallows a
  non-zero exit code, so a failed build or push stops the workflow rather
  than reporting false success.
- **Image scanning on push** and a **lifecycle policy** capping retained
  images keep the repo both safer and cheaper to store.
