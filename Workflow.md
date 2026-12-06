# Workflow

Every change to the repository follows the same path.

```
issue  →  branch  →  pull request (Closes #N)  →  squash merge  →  issue closed
```

## 1. Issue

Every piece of work starts from an issue that describes the context, the tasks and
what is out of scope. Use the **Bug report**, **Feature request** or **Post-release
review** form (the last one is the maintainer's look back at a release), or a free-form
issue from the CLI for maintenance work.

Give every issue a type label, at least one area label and a milestone
(see [[Labels and Milestones|Labels-and-Milestones]]). The pull request that closes
it gets the same labels and milestone.

## 2. Branch

Create a branch from an up-to-date `main`:

```
<type>/<issue-number>-<short-description>
```

Examples: `docs/3-readme-templates`, `feat/12-dictation-hotkey`, `fix/20-audio-crash`.

## 3. Commits

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/):

| Type | Use for |
|------|---------|
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation only |
| `chore` | Maintenance, configuration, tooling |
| `refactor` | Code changes that neither fix a bug nor add a feature |
| `test` | Tests only |
| `ci` | CI workflows |

## 4. Pull request

Open a pull request to `main`. The description follows the template in
`.github/pull_request_template.md` and **must contain `Closes #N`**, so the issue is
linked and closes automatically on merge.

## 5. Merge

Pull requests are merged with **squash** only. The commit on `main` takes the pull
request title and description. The branch is deleted automatically.

Then update the local copy:

```bash
git switch main && git pull --ff-only && git fetch --prune
```

## Releases

A release is a version bump in a pull request, then a tag, a signed `.dmg` and a GitHub
Release, all done by the maintainer: see the
[releasing guide](https://github.com/lorenzotricaricoo/Trama/blob/main/docs/development/releasing.md).

## Wiki changes

The Wiki is a separate repository (`Trama.wiki.git`) without pull requests or rulesets.
Wiki changes still start from an issue, which is closed manually once the pages are published.
