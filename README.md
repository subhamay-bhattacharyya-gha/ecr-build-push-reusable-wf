# GitHub Reusable Workflow : Build and Push Docker Image to ECR

<!-- Row 1: Status - Most Important -->
[![Release](https://github.com/subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf/actions/workflows/release.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf)&nbsp;[![GitHub Action](https://img.shields.io/badge/GitHub-Action-blue?logo=github)](https://github.com/subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf)](https://github.com/subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf)](https://github.com/subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/github/languages/top/subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf)](https://github.com/subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf)](https://github.com/subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf/commits)

<!-- Row 3: Tech Stack -->
[![AWS CLI](https://img.shields.io/badge/AWS-CLI-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf)](https://github.com/subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf)](https://github.com/subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf)](https://github.com/subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/46cdb75f2742e09eef5821f1c4de0ee0/raw/ecr-build-push-reusable-wf.json?)](https://gist.github.com/bsubhamay/46cdb75f2742e09eef5821f1c4de0ee0)

---

A reusable GitHub Actions workflow that builds a Docker image from the calling repository, pushes it to an Amazon ECR repository, and authenticates to AWS with GitHub OIDC. All environment-specific values are passed in as inputs, so the same workflow works across accounts, regions, and repositories.

---

## Contents

- [What it does](#what-it-does)
- [Workflow: `build-push-ecr.yaml`](#workflow-build-push-ecryaml)
- [Inputs](#inputs)
- [Secrets](#secrets)
- [Outputs](#outputs)
- [Permissions](#permissions)
- [Prerequisites](#prerequisites)
- [Example usage](#example-usage)
- [Repository layout](#repository-layout)
- [Releasing](#releasing)
- [Contributing](#contributing)
- [License](#license)

---

## What it does

The workflow runs one job, `build-and-push`, on the runner given by `runner`. It:

1. Checks out the calling repository.
2. Assumes the IAM role in the `AWS_ROLE_ARN` secret through GitHub OIDC, in the region given by `aws_region`.
3. Logs in to Amazon ECR.
4. Deletes every other image in the ECR repository `ecr_repository`: tagged images other than `latest`, and untagged images. Only the `latest` image is kept.
5. Sets up Docker Buildx.
6. Builds the image from `context` using `dockerfile` for `platforms`, then pushes two tags to the ECR repository `ecr_repository`:
   - `<registry>/<ecr_repository>:<commit SHA>`
   - `<registry>/<ecr_repository>:latest`

Build layers are cached in GitHub Actions cache (`type=gha`).

**Warning:** step 4 deletes images on every run, so each build removes the previous build's images from the repository. Any consumer that pulls an older image by its commit SHA will fail once that image is gone.

---

## Workflow: `build-push-ecr.yaml`

The workflow is triggered by `workflow_call`. It is not run directly; a caller workflow invokes it with `uses:`.

File: [.github/workflows/build-push-ecr.yaml](.github/workflows/build-push-ecr.yaml)

---

## Inputs

| Name | Required | Default | Description |
| --- | --- | --- | --- |
| `aws_account_id` | Yes | — | AWS account ID that owns the ECR repository. Declared but not read by the current workflow; the role comes from `AWS_ROLE_ARN`. |
| `aws_region` | Yes | — | AWS region of the ECR repository and the region used for OIDC authentication. |
| `ecr_repository` | Yes | — | ECR repository name, not the full URI. For example `my-app`. |
| `context` | No | `.` | Docker build context, relative to the repository root. |
| `dockerfile` | No | `Dockerfile` | Path to the Dockerfile, relative to the repository root. |
| `platforms` | No | `linux/arm64` | Target platforms for the image, comma-separated. For example `linux/amd64,linux/arm64`. |
| `runner` | No | `ubuntu-24.04-arm` | Runner label for the job. Pick a runner whose architecture matches `platforms`, or use emulation. |

---

## Secrets

| Name | Required | Description |
| --- | --- | --- |
| `AWS_ROLE_ARN` | Yes | ARN of the IAM role the workflow assumes through GitHub OIDC. |

---

## Outputs

The workflow declares no outputs. The image URI is not returned to the caller; the caller can build it from the registry, `ecr_repository`, and the commit SHA.

---

## Permissions

The workflow requests `contents: read` and `id-token: write`. A reusable workflow can only receive permissions that the caller grants, so the caller must include both in its own `permissions:` block (at workflow or job level).

---

## Prerequisites

Before the workflow can run successfully:

- **ECR repository:** the repository named by `ecr_repository` must already exist in the account and region. The workflow pushes to it and does not create it.
- **Dockerfile:** the file at `dockerfile` must exist in the calling repository, and `context` must contain everything it copies.
- **OIDC trust:** the IAM role in `AWS_ROLE_ARN` must trust GitHub's OIDC provider for the calling repository.
- **IAM permissions:** the role needs `ecr:GetAuthorizationToken` and, on the repository, `ecr:BatchCheckLayerAvailability`, `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`, `ecr:CompleteLayerUpload`, `ecr:PutImage`, `ecr:ListImages`, and `ecr:BatchDeleteImage`.

---

## Example usage

This caller runs on pushes to `main`. It passes the image settings as inputs and the role ARN as a secret.

```yaml
name: Build and Push Image
run-name: Build and push ${{ github.repository }} by ${{ github.actor }}

on:
  push:
    branches:
      - main

permissions:
  contents: read
  id-token: write

jobs:
  build-and-push:
    uses: subhamay-bhattacharyya-gha/ecr-build-push-reusable-wf/.github/workflows/build-push-ecr.yaml@main
    with:
      aws_account_id: "123456789012"
      aws_region: us-east-1
      ecr_repository: my-app
      context: .
      dockerfile: Dockerfile
      platforms: linux/arm64
      runner: ubuntu-24.04-arm
    secrets:
      AWS_ROLE_ARN: ${{ secrets.AWS_ROLE_ARN }}
```

Pin `@main` to a release tag (for example `@v1.0.0`) in production callers.

---

## Repository layout

```text
.github/
  workflows/
    build-push-ecr.yaml       # The reusable workflow
    release.yaml              # semantic-release on push to main
    create-branch.yaml        # Creates a feature branch when an issue is assigned
    notify.yaml               # Slack notification on new issues and PRs
    claude.yaml               # Claude Code on @claude mentions
scripts/plugins/              # Custom semantic-release plugins
CHANGELOG.md                  # Generated by semantic-release
```

---

## Releasing

Releases are automated with [semantic-release](https://github.com/semantic-release/semantic-release). A push to `main` runs the `Release` workflow, which reads [Conventional Commit](https://www.conventionalcommits.org/) messages to decide the next version, updates `CHANGELOG.md`, tags the release, and publishes it on GitHub.

Use `feat:` for a new feature, `fix:` for a bug fix, and `feat!:` or a `BREAKING CHANGE:` footer for a breaking change.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

MIT. See [LICENSE](LICENSE).
