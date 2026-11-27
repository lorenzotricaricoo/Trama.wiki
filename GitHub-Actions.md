# GitHub Actions

Settings under Settings → Actions → General. Configured in [#2](https://github.com/lorenzotricaricoo/Trama/issues/2).

## Workflows

| Workflow | File | Runs on | Jobs |
|----------|------|---------|------|
| **CI** | `.github/workflows/ci.yml` | Every pull request and every push to `main` | **Frontend** (Ubuntu): Prettier, ESLint, TypeScript, Vitest, Vite build · **Rust** (macOS, Apple Silicon): rustfmt, clippy with `-D warnings`, tests |

Added in [#21](https://github.com/lorenzotricaricoo/Trama/issues/21). Both jobs are required
checks on `main` (see [[Branch Protection|Branch-Protection]]). A new push to a pull request
cancels the run still in progress; actions check out without persisted credentials.

## Dependabot

`.github/dependabot.yml` checks GitHub Actions, Cargo and npm (`apps/desktop`) every week.
Minor and patch updates are grouped into one pull request per ecosystem; the pull requests get
the `chore` and `area: build` labels and the `MVP` milestone. Dependabot pull requests are the
only ones that do not start from an issue.

## Allowed actions

| Setting | Value |
|---------|-------|
| Actions | Enabled |
| Allowed actions | GitHub-owned actions and actions from **verified creators** only |
| Extra allowed patterns | None |
| Require actions to be pinned to a full-length commit SHA | **On** |

Pinning to a SHA (for example `actions/checkout@<40-char-sha>  # v4.2.2`) instead of a
tag (`@v4`) protects against a tag being moved to malicious code.
Dependabot keeps the SHAs up to date.

## Workflow permissions

| Setting | Value | Why |
|---------|-------|-----|
| Default `GITHUB_TOKEN` permissions | **Read-only** | Workflows ask for write access explicitly, job by job |
| Allow Actions to create and approve pull requests | Off | A workflow cannot approve its own changes |

## Pull requests from forks

| Setting | Value |
|---------|-------|
| Approval required for workflows from forks | First-time contributors only |
