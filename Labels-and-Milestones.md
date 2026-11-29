# Labels and Milestones

Configured in [#6](https://github.com/lorenzotricaricoo/Trama/issues/6). The `spike` and `design` types and the `knowledge`, `agents` and `providers` areas were added with the Planning milestone.

## Labels

Labels are grouped by prefix and color. An issue usually has **one type**, **one or more areas**
and, when useful, a platform, a priority and a status.

### Type

| Label | Use for |
|-------|---------|
| `bug` | Something isn't working (set by the Bug report form) |
| `enhancement` | New feature or improvement (set by the Feature request form) |
| `documentation` | Documentation only |
| `chore` | Maintenance, configuration, tooling |
| `spike` | Time-boxed experiment that answers a technical question |
| `design` | Information architecture, visual design, prototypes |

### Area

| Label | Covers |
|-------|--------|
| `area: audio` | Microphone and system audio capture |
| `area: transcription` | Speech-to-text engine and models |
| `area: dictation` | Dictation and text insertion |
| `area: meetings` | Meeting recording and notes |
| `area: ui` | User interface |
| `area: storage` | Database, index and export |
| `area: knowledge` | Curator, entities, wiki pages, chat and search |
| `area: agents` | MCP server and CLI for AI agents |
| `area: providers` | LLM and embedding providers and model configuration |
| `area: build` | Build, packaging, CI and releases |
| `area: repo` | GitHub configuration and project docs |

### Platform

Only for work that concerns a single operating system.

| Label | Use for |
|-------|---------|
| `platform: macos` | Specific to macOS |
| `platform: windows` | Specific to Windows |

### Priority

| Label | Meaning |
|-------|---------|
| `priority: high` | Do next |
| `priority: medium` | Planned |
| `priority: low` | Nice to have |

### Status

| Label | Meaning |
|-------|---------|
| `status: blocked` | Waiting on something else |
| `status: needs decision` | Needs a decision before work starts |

### Resolution and other

| Label | Use for |
|-------|---------|
| `duplicate` | Already reported elsewhere |
| `invalid` | Not a real problem |
| `wontfix` | Will not be worked on |
| `accessibility` | Barrier affecting people with disabilities |

`question`, `help wanted` and `good first issue` were removed: questions go to
[Discussions](https://github.com/lorenzotricaricoo/Trama/discussions), and the other two
can be added back when external contributors arrive.

## Milestones

Milestones group issues by project phase. They have no due dates for now.

| Milestone | Scope | State |
|-----------|-------|-------|
| `Repository setup` | GitHub configuration, base files and Wiki | Closed |
| `Planning` | Vision, MVP scope, design and tech stack decisions (ADRs) | Closed |
| `MVP` | Phase 1 of the vision: record, transcribe, summarize and search; released as 0.1.0 | Open until the last check, #31 |
| `Phase 2: The curator` | Projects and people found automatically, with their items; wiki pages with citations; review queue; undoable history; released as 0.2.0 | Closed |

A phase's milestone closes with its release. Follow-up work after the release, such as the
documentation of the new version, can still be filed in it.

Every issue and pull request belongs to a milestone.
