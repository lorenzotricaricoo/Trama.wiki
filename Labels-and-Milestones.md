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

Milestones group issues by project phase and, after a release, by patch release. They have no due dates for now.

| Milestone | Scope | State |
|-----------|-------|-------|
| `Repository setup` | GitHub configuration, base files and Wiki | Closed |
| `Planning` | Vision, MVP scope, design and tech stack decisions (ADRs) | Closed |
| `MVP` | Phase 1 of the vision: record, transcribe, summarize and search; released as 0.1.0 | Closed |
| `Phase 2: The curator` | Projects and people found automatically, with their items; wiki pages with citations; review queue; undoable history; released as 0.2.0 | Closed |
| `0.2.1` | Second read and trash: the bugs of the 0.2.0 review that touch real data | Closed |
| `0.2.2` | A curator that is robust and measured: atomic runs, provider client, calibration of split extraction | Closed |
| `0.2.3` | The curator stops asking about items ([ADR 0010](https://github.com/lorenzotricaricoo/Trama/blob/main/docs/adr/0010-curator-asks-only-about-people-and-projects.md)); UI state and diagnosis | Closed |
| `0.2.4` | The core owns the rules: edit rules, read models and errors out of the shell | Closed |
| `0.2.5` | Contract and tests: generated types, shared fixtures and UI pieces; source text read as data, and a checked model step for the copies of a long meeting | Closed |
| `0.2.6` | The copies of a long meeting, tuned and measured; links measured on split sources; the test seams of the reviews; Tauri crates and npm packages on the same minor | Closed |
| `0.2.7` | Cleanup after the 0.2.0 review: dead code, large files, docs, Wiki and CI. Reopened on 6 December 2026: its first issues were rewritten after ADR 0010 and moved to 0.2.3 and 0.2.4. The release also carries the first version of the MCP connection, whose issues are in `Phase 3: Use the knowledge` | Closed |
| `0.2.8` | What was left of the 0.2.7 cleanup: dead code, large files, docs, Wiki and CI | Open |
| `Phase 3: Use the knowledge` | A read-only MCP server with the project brief, the task brief and access to sources; then search and chat with citations and the import of documents; released as 0.3.0 | Open |
| `Windows` | Trama on Windows: a development build that opens, then recording, the credential store and the installer | Open |
| `Maintenance` | Dependency updates and upkeep that belong to no release | Open, never closes |

A phase's or a patch release's milestone closes with its release. The issues of a patch
release are opened when that release starts. Follow-up work after the release, such as the
documentation of the new version, can still be filed in it.

Every issue and pull request belongs to a milestone.
