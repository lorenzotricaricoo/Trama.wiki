# GitHub Actions

Settings under Settings → Actions → General. Configured in [#2](https://github.com/lorenzotricaricoo/Trama/issues/2).
There are no workflows yet.

## Allowed actions

| Setting | Value |
|---------|-------|
| Actions | Enabled |
| Allowed actions | GitHub-owned actions and actions from **verified creators** only |
| Extra allowed patterns | None |
| Require actions to be pinned to a full-length commit SHA | **On** |

Pinning to a SHA (for example `actions/checkout@<40-char-sha>  # v4.2.2`) instead of a
tag (`@v4`) protects against a tag being moved to malicious code.
Dependabot will keep the SHAs up to date once `dependabot.yml` is added with the first CI workflow.

## Workflow permissions

| Setting | Value | Why |
|---------|-------|-----|
| Default `GITHUB_TOKEN` permissions | **Read-only** | Workflows ask for write access explicitly, job by job |
| Allow Actions to create and approve pull requests | Off | A workflow cannot approve its own changes |

## Pull requests from forks

| Setting | Value |
|---------|-------|
| Approval required for workflows from forks | First-time contributors only |
