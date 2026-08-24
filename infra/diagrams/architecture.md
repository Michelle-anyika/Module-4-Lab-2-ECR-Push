# Architecture Diagram — ECR Push Lab

```mermaid
flowchart LR
    Dev["Developer"] -- "git push (any branch)" --> Repo["GitHub repo\napp code + Dockerfile + workflow"]
    Repo --> GHA["GitHub Actions\nbuild-push.yml"]

    subgraph GHA_Steps["Workflow steps"]
        direction TB
        OIDC["Request OIDC token\n(id-token: write)"]
        AssumeRole["sts:AssumeRoleWithWebIdentity"]
        Build["docker/build-push-action\nbuild image"]
        Push["Push 2 tags:\nanyikamichelle_ecr-push-app\nanyikamichelle_ecr-push-app-<sha>"]
        OIDC --> AssumeRole --> Build --> Push
    end

    GHA --> GHA_Steps

    subgraph AWS["AWS Account"]
        OIDCProvider["IAM OIDC Provider\ntoken.actions.githubusercontent.com"]
        Role["IAM Role\necr-push-lab-github-actions-role\ntrust: repo:Michelle-anyika/<this-repo>:*"]
        ECR["Private ECR repo\nscan-on-push, lifecycle policy,\nrepo policy: this role only"]
        RepoPolicy["ECR repository policy\nallows push actions only\nfrom the role above"]
    end

    AssumeRole -- "federates via" --> OIDCProvider
    OIDCProvider --> Role
    Push --> ECR
    RepoPolicy -.enforces.-> ECR
    Role -.authorized by.-> RepoPolicy
```

## What this shows

- **No stored AWS credentials anywhere** — GitHub issues a short-lived OIDC
  token per workflow run; AWS trades it for temporary credentials scoped to
  `ecr-push-lab-github-actions-role`.
- **Defense in depth on "who can push"**: both the IAM role's identity
  policy (`infra/ecr.yaml`, `GitHubActionsEcrPushRole`) *and* the ECR
  repository's resource policy (`ECRRepositoryPolicy`) independently
  restrict actions to push-only, scoped to exactly this one repository ARN.
- **Trust condition is repo-scoped**: the OIDC trust policy's
  `token.actions.githubusercontent.com:sub` condition only matches tokens
  minted for this specific GitHub repo — a workflow in any other repo,
  even in the same GitHub org, cannot assume this role.
