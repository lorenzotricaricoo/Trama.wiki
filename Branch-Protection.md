# Branch Protection

`main` is protected by the repository ruleset **Protect main**
(Settings → Rules → Rulesets). Configured in [#2](https://github.com/lorenzotricaricoo/Trama/issues/2).

## Target

The default branch (`~DEFAULT_BRANCH`), currently `main`. Enforcement: **active**.

## Rules

| Rule | Effect |
|------|--------|
| Restrict deletions | `main` cannot be deleted |
| Block force pushes | The history of `main` cannot be rewritten |
| Require linear history | No merge commits on `main` |
| Require a pull request before merging | Every change reaches `main` through a pull request |
| — Required approvals | **0**: with a single maintainer, authors cannot approve their own pull requests |
| — Require conversation resolution | All review threads must be resolved before merging |
| — Allowed merge methods | Squash only |
| Require status checks to pass | The **Frontend** and **Rust** jobs of the CI workflow must pass, on a branch up to date with `main`. Added in [#21](https://github.com/lorenzotricaricoo/Trama/issues/21) |

## Bypass

| Who | Mode | Meaning |
|-----|------|---------|
| Repository admin role | **Pull requests only** | The admin can merge a pull request even if a rule fails, but cannot push directly to `main` |

In practice: **nobody pushes directly to `main`**, the admin included.
Even small changes go through a branch and a pull request.

## Planned additions

- **Tag ruleset for `v*`**: added when releases start, so only the maintainer can
  create, move or delete release tags.
