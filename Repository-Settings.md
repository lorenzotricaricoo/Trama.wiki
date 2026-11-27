# Repository Settings

Configured in [#2](https://github.com/lorenzotricaricoo/Trama/issues/2).

## About

| Setting | Value |
|---------|-------|
| Visibility | Public |
| Description | Desktop app for meetings, transcription and dictation — macOS & Windows. |
| Website | Empty (to be added when there is a project page) |
| Topics | `desktop-app`, `macos`, `windows`, `transcription`, `speech-to-text`, `dictation`, `meeting-notes` |
| License | MIT |

Stack topics (for example `rust`) will be added once the stack is decided.

**Social preview image:** not set yet, waiting for the project logo. Until then GitHub
shows its automatic preview (owner avatar and repository name).

## Features

| Feature | Status | Used for |
|---------|--------|----------|
| Issues | On | Every piece of work starts from an issue |
| Projects | On | Planning boards |
| Wiki | On | This documentation |
| Discussions | On | Questions and ideas (linked from the issue chooser) |

Blank issues are disabled: new issues use the **Bug report** or **Feature request**
forms in `.github/ISSUE_TEMPLATE/`.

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
