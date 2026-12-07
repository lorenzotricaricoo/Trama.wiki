# Trama Wiki

Trama is a desktop app for meetings and notes: it records and transcribes meetings
locally, keeps your notes next to them, and a curator keeps your projects and people up to
date with your own AI provider. It runs on macOS only (14.2+, Apple silicon) for now.

The project is released: **0.2.0** closes phase 1 (record, transcribe, summarize, notes,
search) and phase 2 (the curator) of the [vision](https://github.com/lorenzotricaricoo/Trama/blob/main/docs/vision.md).
The current version is **0.2.7**: the patch releases 0.2.1 to 0.2.6 work through the
[review of 0.2.0](https://github.com/lorenzotricaricoo/Trama/issues/147), one milestone each,
and 0.2.7 starts phase 3 with a first version of the MCP connection, which lets Claude read
the library.
The decisions behind it are the
[ADRs](https://github.com/lorenzotricaricoo/Trama/tree/main/docs/adr), and how a version is
published is in the [releasing guide](https://github.com/lorenzotricaricoo/Trama/blob/main/docs/development/releasing.md).
Releases are on the [releases page](https://github.com/lorenzotricaricoo/Trama/releases).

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
| [Labels and Milestones](Labels-and-Milestones) | How issues are classified and grouped by phase and patch release |

## Keeping this Wiki up to date

When a repository setting changes, update the matching page in the same session.
Every change starts from an issue (see [[Workflow]]).
