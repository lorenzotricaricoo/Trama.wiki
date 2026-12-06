# Repository Settings

Configured in [#2](https://github.com/lorenzotricaricoo/Trama/issues/2).

## About

| Setting | Value |
|---------|-------|
| Visibility | Public |
| Description | Meetings and notes that organize themselves: local transcription, summaries, and projects and people kept up to date by an AI curator, with citations. macOS. |
| Website | Empty (to be added when there is a project page) |
| Topics | `desktop-app`, `knowledge-base`, `local-first`, `macos`, `meeting-notes`, `second-brain`, `speech-to-text`, `tauri`, `transcription` |
| License | MIT |

**Social preview image:** not set yet, waiting for the project logo. Until then GitHub
shows its automatic preview (owner avatar and repository name).

## Features

| Feature | Status | Used for |
|---------|--------|----------|
| Issues | On | Every piece of work starts from an issue |
| Projects | On | Planning boards |
| Wiki | On | This documentation |
| Discussions | On | Questions and ideas (linked from the issue chooser) |

Blank issues are disabled: new issues use one of the three forms in
`.github/ISSUE_TEMPLATE/`:

| Form | Label | Used for |
|------|-------|----------|
| **Bug report** | `bug` | Something that does not work as expected |
| **Feature request** | `enhancement` | A new feature or an improvement |
| **Post-release review** | `chore`, `area: repo` | The look back at a release once it is out (maintainer), the last step of the [releasing guide](https://github.com/lorenzotricaricoo/Trama/blob/main/docs/development/releasing.md) |

The issue chooser also links to Discussions (questions and ideas) and to the private
security advisory form.

### Discussions categories

Configured in [#7](https://github.com/lorenzotricaricoo/Trama/issues/7). The default
`General`, `Polls` and `Show and tell` categories were removed.

| Category | Who can start a discussion | Used for |
|----------|----------------------------|----------|
| Announcements | Maintainers only | Project updates |
| Q&A | Anyone | Questions; an answer can be marked as accepted |
| Ideas | Anyone | Feature ideas before they become issues |

## Pull requests and merge

| Setting | Value | Why |
|---------|-------|-----|
| Squash merge | **Only method allowed** | One commit per pull request on `main` |
| Merge commit | Off | Keeps the history linear |
| Rebase merge | Off | Avoids bringing work-in-progress commits to `main` |
| Squash commit message | Pull request title + description | The commit on `main` explains the change and includes `Closes #N` |
| Auto-merge | On | A pull request can merge by itself once its checks pass |
| Always suggest updating branch | On | Shows the "Update branch" button when `main` moves ahead |
| Delete head branch after merge | On | No stale branches on GitHub |
