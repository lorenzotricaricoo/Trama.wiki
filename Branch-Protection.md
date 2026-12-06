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
| Require status checks to pass | The **Frontend** and **Rust** jobs of the CI workflow must pass. The branch does not have to be up to date with `main` (the ruleset has "Require branches to be up to date before merging" off), so a pull request can merge on a check that ran on an older `main`. Added in [#21](https://github.com/lorenzotricaricoo/Trama/issues/21) |

## Bypass

| Who | Mode | Meaning |
|-----|------|---------|
| Repository admin role | **Pull requests only** | The admin can merge a pull request even if a rule fails, but cannot push directly to `main` |

In practice: **nobody pushes directly to `main`**, the admin included.
Even small changes go through a branch and a pull request.

## Release tags

There is no ruleset on tags: **Protect main** is the only ruleset of the repository. The
nine releases published so far (`v0.1.0-alpha.1` to `v0.2.6`) are tagged by the maintainer
from their Mac ([releasing guide](https://github.com/lorenzotricaricoo/Trama/blob/main/docs/development/releasing.md)),
and nothing stops anyone with write access from moving or deleting a `v*` tag.

## Planned additions

- **Tag ruleset for `v*`**: still to do, so that only the maintainer can create, move or
  delete release tags. It is a repository setting, tracked in
  [#277](https://github.com/lorenzotricaricoo/Trama/issues/277).
- **Up-to-date branches**: the status check rule can require a branch to be up to date
  with `main`; it is off today. Turn it on, or leave it off on purpose, and say which
  here.
