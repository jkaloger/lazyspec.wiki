# STORY-077 — Git status gutter in main document list

🟢 `accepted` · [[story|Stories]] · 2026-03-23 · agent · edited 2026-03-27

> **Implements** [[RFC-031|RFC-031-git-status-gutter-in-tui]] Git Status Gutter in TUI 🟢

## Context

The TUI document list currently gives no indication of which files have uncommitted git changes. Users have to switch to a terminal or run `git status` separately to know what they've modified. This story adds a git-signs-style colored gutter to the left of the primary document tree view, providing at-a-glance change status.

## Acceptance Criteria

- Given a document that is untracked or newly added to git,
  when the main document list is rendered,
  then a green bar appears in the gutter column for that document's row.

- Given a document whose content has been modified since the last commit,
  when the main document list is rendered,
  then a yellow bar appears in the gutter column for that document's row.

- Given a document with no uncommitted changes,
  when the main document list is rendered,
  then the gutter column for that row is empty.

- Given a partially staged document (some changes staged, some unstaged),
  when the main document list is rendered,
  then a yellow bar appears in the gutter column (treated as modified).

- Given the TUI is opened inside a git repository,
  when the main document list first renders,
  then `git status --porcelain` is called once and the result is cached.

- Given a cached git status exists,
  when a document is created, saved, or deleted,
  then the cache is invalidated and refreshed on the next render.

- Given the TUI is opened outside a git repository,
  when the main document list is rendered,
  then no gutter indicators are shown and no errors are raised.

- Given a document that was renamed according to `git status --porcelain`,
  when the main document list is rendered,
  then a yellow bar appears in the gutter column for that document's row.

## Scope

### In Scope

- Querying git status via `git status --porcelain`
- Parsing porcelain output to classify files as new/untracked, modified, or unchanged
- Synchronous caching of git status, invalidated on document create/save/delete events
- Rendering a single-character gutter column as the leftmost column in the main document tree view
- Green gutter for new/untracked files, yellow for modified files
- Handling non-git-repo and renamed-file edge cases

### Out of Scope

- Gutter rendering in search results or filtered views (Story 2)
- Status field diffing against HEAD (comparing YAML frontmatter)
- Background/async refresh of git status cache
- Deleted file indicators (deleted files do not appear in the document list)

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-091|ITERATION-091-git-status-gutter-in-main-document-list]] Git status gutter in main document list

**Implements**

- 🟢 [[RFC-031|RFC-031-git-status-gutter-in-tui]] Git Status Gutter in TUI

**Related to**

- 🟡 [[SPEC-018|SPEC-018-git-status-integration]] Git Status Integration

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_091["ITERATION-091 Git status gutter in main document list"]
  RFC_031["RFC-031 Git Status Gutter in TUI"]
  SPEC_018["SPEC-018 Git Status Integration"]
  STORY_077["STORY-077 Git status gutter in main document list"]
  STORY_077 -->|implements| RFC_031
  ITERATION_091 -->|implements| STORY_077
  SPEC_018 -->|related-to| STORY_077
  style STORY_077 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-077-git-status-gutter-in-main-document-list.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/stories/STORY-077-git-status-gutter-in-main-document-list.md) · mirror, do not edit here</sub>
