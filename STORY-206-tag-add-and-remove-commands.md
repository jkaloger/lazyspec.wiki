# STORY-206 — Tag add and remove commands

🟢 `accepted` · [[story|Stories]] · 2026-04-13 · jkaloger · edited 2026-07-16

> **Implements** [[RFC-037|RFC-037-github-issues-document-store]] GitHub Issues Document Store 🟢

## Context

[[RFC-037|RFC-037-github-issues-document-store]] specifies bidirectional tag/label sync: "tags added via lazyspec are pushed as labels" and "Labels are created automatically if they don't exist on the repo." The `update` command handles title, status, and body, but there is no CLI command to add or remove tags from a document. Tags can only be changed by hand-editing YAML frontmatter (filesystem) or manually applying labels on GitHub (github-issues). A `tag` command with `add` and `remove` subcommands closes this gap across both backends.

## Acceptance Criteria

### AC: Add tag to filesystem document

**Given** a filesystem document `RFC-001` with `tags: [architecture]`
**When** the user runs `lazyspec tag add RFC-001 security`
**Then** the document's frontmatter `tags` field contains `[architecture, security]` and the command outputs the updated document metadata

### AC: Add multiple tags at once

**Given** a filesystem document with `tags: []`
**When** the user runs `lazyspec tag add RFC-001 auth refactor cleanup`
**Then** all three tags are present in the document's `tags` field

### AC: Add tag is idempotent

**Given** a document with `tags: [auth]`
**When** the user runs `lazyspec tag add <ID> auth`
**Then** the tags field remains `[auth]` (no duplicate) and the command succeeds without error

### AC: Remove tag from filesystem document

**Given** a filesystem document with `tags: [auth, refactor]`
**When** the user runs `lazyspec tag remove <ID> auth`
**Then** the tags field becomes `[refactor]`

### AC: Remove nonexistent tag is a no-op

**Given** a document with `tags: [auth]`
**When** the user runs `lazyspec tag remove <ID> cleanup`
**Then** the command succeeds without error and tags remain `[auth]`

### AC: Add tag to github-issues document creates label if needed

**Given** a github-issues document `ITERATION-042`
**When** the user runs `lazyspec tag add ITERATION-042 security`
**Then** the label `security` is created on the repo if it does not exist, and the label is applied to the issue

### AC: Remove tag from github-issues document

**Given** a github-issues document with labels `[security, auth, lazyspec:iteration]`
**When** the user runs `lazyspec tag remove ITERATION-042 security`
**Then** the `security` label is removed from the issue, and the `lazyspec:iteration` label is unaffected

### AC: JSON output

**Given** any document
**When** the user runs `lazyspec tag add <ID> foo --json`
**Then** the output is a JSON object containing the updated document metadata including the new tags list

### AC: Tag command updates local cache for github-issues

**Given** a github-issues document
**When** the user runs `lazyspec tag add <ID> foo`
**Then** the local cache file for that document reflects the updated tags

## Scope

### In Scope

- `lazyspec tag add <DOC_ID> <TAG>...` subcommand
- `lazyspec tag remove <DOC_ID> <TAG>...` subcommand
- Filesystem backend: YAML `tags:` field rewriting
- GitHub-issues backend: label add/remove via `gh` CLI, auto-creation of missing labels
- `--json` flag on both subcommands
- Local cache update after github-issues tag mutations

### Out of Scope

- `tag list` subcommand (use `lazyspec show` instead)
- TUI tag editing (existing keybindings cover this)
- Tag rename or bulk tag operations
- Git-ref backend tag support (deferred until needed)
- Tag validation or controlled vocabulary enforcement

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-293|ITERATION-293-tag-add-and-remove-cli-commands]] Tag add and remove CLI commands

**Implements**

- 🟢 [[RFC-037|RFC-037-github-issues-document-store]] GitHub Issues Document Store

**Related to**

- 🟢 [[STORY-207|STORY-207-tag-mutations-propagate-to-every-backend-or-fail-loudly]] Tag mutations propagate to every backend or fail loudly

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_293["ITERATION-293 Tag add and remove CLI commands"]
  RFC_037["RFC-037 GitHub Issues Document Store"]
  STORY_206["STORY-206 Tag add and remove commands"]
  STORY_207["STORY-207 Tag mutations propagate to every backend or fail loudly"]
  STORY_206 -->|implements| RFC_037
  ITERATION_293 -->|implements| STORY_206
  STORY_207 -->|related-to| STORY_206
  style STORY_206 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-206-tag-add-and-remove-commands.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/stories/STORY-206-tag-add-and-remove-commands.md) · mirror, do not edit here</sub>
