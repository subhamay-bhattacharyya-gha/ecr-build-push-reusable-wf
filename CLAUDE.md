# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Purpose

This repo publishes a reusable GitHub Actions workflow, `.github/workflows/build-push-ecr.yaml`. Other repositories call it with `uses:` to build a Docker image from a Dockerfile, and push it to an Amazon ECR repository. Authentication uses GitHub OIDC, through an IAM role built from environment variables.

The main artifact is the workflow. Any change to its inputs, secrets, outputs, or steps is a change to a public interface, so update [README.md](README.md) in the same change.

## Key files

- `.github/workflows/build-push-ecr.yaml`: the reusable workflow (`on: workflow_call`).
- `.github/workflows/release.yaml`: semantic-release on push to `main`.
- `.github/workflows/create-branch.yaml`, `notify.yaml`, `claude.yaml`: repo automation. Leave these alone unless the task names them.
- `scripts/plugins/`: custom semantic-release plugins, wired through `package.json` and `.releaserc.json`.

## Reusable workflow conventions

- Environment-specific values are inputs (ECR repository, build context, Dockerfile, platforms, runner, environment). Do not hard-code them.
- The job sets `environment: ${{ inputs.environment }}` and reads these variables from that GitHub environment: `AWS_ACCOUNT_ID` and `AWS_OIDC_ROLE_NAME` (into job-level `env`, used to build the role ARN), and `AWS_REGION`. These are the only `vars.*` the workflow reads. Do not add more without updating the README.
- The workflow takes no secrets. Do not add `on.workflow_call.secrets` or read any `secrets.*` value without updating the README.
- `workflow_call` inputs only support `string`, `boolean`, and `number`. There is no `choice` type. Use `string` and validate in a step if a value must be restricted.
- A reusable workflow can only use permissions the caller grants. Keep `id-token: write` and `contents: read` declared, and say in the README that callers must grant them.
- The image is tagged with `${{ github.sha }}` and `latest` in the ECR repository. Keep both tags unless the user asks to change them.
- The "Delete old images (keep latest)" step runs before the build and deletes every tagged image except `latest`, plus untagged images. Keep it before the push step. It needs `ecr:ListImages` and `ecr:BatchDeleteImage`, which the README lists as prerequisites. Delete by tag, not digest, so an image that also has `latest` survives.
- The registry is read from the `amazon-ecr-login` step output. Do not build the registry URI by hand.
- Build caching uses `type=gha`. Keep it unless the user asks to change it.
- When you add, rename, or remove an input or variable, update all of these together: the `on.workflow_call` block, the README inputs and variables tables and caller example, and this file.
- Defaults that are visible to callers (`platforms: linux/arm64`, `runner: ubuntu-24.04-arm`, `dockerfile: Dockerfile`, `context: "."`) are part of the public interface. Change them only with a `feat!:` or a `BREAKING CHANGE:` note in the commit.
- Pin third-party actions to versions that run on Node 24. GitHub is deprecating Node 20 actions, and the runner warns when one runs. Current pins: `actions/checkout@v7.0.1`, `aws-actions/configure-aws-credentials@v6`, `aws-actions/amazon-ecr-login@v2`, `docker/setup-buildx-action@v4`, `docker/build-push-action@v7`. Before adding or bumping an action, check its `action.yml` for `using: node24`.

## Validating changes

- Lint workflows with `actionlint` before committing.
- The workflow cannot be fully tested locally because it needs AWS OIDC, an ECR repository, and a Docker build. Say so in the summary if you could not run it end to end.

## Commits and releases

- Use [Conventional Commits](https://www.conventionalcommits.org/). Commit types decide the version bump: `feat:` is minor, `fix:` is patch, and `feat!:` or a `BREAKING CHANGE:` footer is major.
- Pushes to `main` run semantic-release. It updates `CHANGELOG.md` and creates a tag. Do not edit `CHANGELOG.md` by hand.
- Use `chore(deps)` or `chore(deps-dev)` for dependency bumps. Dependabot already uses that format.

## Documentation

- [README.md](README.md) is the public interface doc. Keep its inputs, variables, and outputs tables in sync with the workflow's `on.workflow_call` block and its `vars.*` reads.
- README examples use `@main`. Keep the note under them that production callers should pin a release tag.
