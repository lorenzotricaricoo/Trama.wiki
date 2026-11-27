# Trama Wiki

Trama is a desktop app for meetings, transcription and dictation, for macOS and Windows.
The project is in **early planning**: the architecture and tech stack are not decided yet.

This Wiki documents what is **not visible from the code**: how the GitHub repository is
configured, and how work moves from an idea to the `main` branch.

## Pages

| Page | What it covers |
|------|----------------|
| [Repository Settings](Repository-Settings) | About, features, pull requests and merge |
| [Branch Protection](Branch-Protection) | The ruleset that protects `main` |
| [Security](Security) | Dependabot, secret scanning, vulnerability reporting |
| [GitHub Actions](GitHub-Actions) | Which actions can run and with which permissions |
| [Workflow](Workflow) | Issue → branch → pull request → squash merge |
| [Labels and Milestones](Labels-and-Milestones) | How issues are classified and grouped by phase |

## Keeping this Wiki up to date

When a repository setting changes, update the matching page in the same session.
Every change starts from an issue (see [[Workflow]]).
