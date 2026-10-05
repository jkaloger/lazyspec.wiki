# STORY-098 — GitHub Issues TUI integration

🟢 `accepted` · [[story|Stories]] · 2026-03-27 · jkaloger · edited 2026-03-29

> **Implements** [[RFC-037|RFC-037-github-issues-document-store]] GitHub Issues Document Store 🟢

## Context

GitHub Issues documents are integrated into the TUI alongside filesystem and git-ref documents. Users can edit issues directly in their configured editor, with changes synchronized back to GitHub on save. The unified document engine handles all three sources seamlessly, while background cache refreshes keep data current and sync status indicators provide visibility into document freshness.

## Acceptance Criteria

### AC: GitHub Issues appear in document list

Given the TUI is displaying documents from multiple sources
When a user views the document list
Then GitHub Issues documents appear alongside filesystem and git-ref documents

### AC: Open and edit issue in external editor

Given a GitHub Issues document is selected
When the user presses `e`
Then the document opens in $EDITOR and on close, changes are pushed to GitHub with an optimistic lock check

### AC: Optimistic lock conflict detection

Given a document has been fetched and modified locally
When the user saves and the TUI attempts to push
Then if a conflict is detected, the user is warned before overwriting

### AC: Cycle issue status

Given a GitHub Issues document is selected
When the user presses `s`
Then the status cycles between open and closed states for lifecycle issues, or updates frontmatter for non-lifecycle documents

### AC: Sync indicator in status bar

Given documents are being synchronized with GitHub
When the TUI is running
Then the status bar displays a sync indicator showing the last fetch timestamp

### AC: Warning for stale cached documents

Given cached documents exist
When documents have not been refreshed for more than 2x their TTL
Then a warning indicator appears on affected documents

### AC: Background cache refresh

Given the TUI is running
When the poll cycle executes
Then stale documents are automatically refreshed from the cache backend

## Scope

### In Scope

- GitHub Issues document display in TUI alongside other document sources
- Editor integration with optimistic locking and conflict detection
- Status cycling for issue lifecycle management
- Sync status indicator in status bar
- Warning indicators for stale cached documents
- Background cache refresh during TUI poll cycles

### Out of Scope

- Native HTTP client implementation for background refresh
- Rate limit UI or throttling visualization

---

## Relations

**Implemented by** — 0/3 complete

- 🟢 [[ITERATION-123|ITERATION-123-github-issues-tui-integration]] GitHub Issues TUI Integration
- 🟢 [[ITERATION-135|ITERATION-135-tui-poll-uses-issuecache-fetch-all]] TUI poll uses IssueCache::fetch_all
- 🟢 [[ITERATION-140|ITERATION-140-tui-link-edits-propagate-to-github-issues-frontmatter]] TUI link edits propagate to GitHub Issues frontmatter

**Implements**

- 🟢 [[RFC-037|RFC-037-github-issues-document-store]] GitHub Issues Document Store

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_123["ITERATION-123 GitHub Issues TUI Integration"]
  ITERATION_135["ITERATION-135 TUI poll uses IssueCache::fetch_all"]
  ITERATION_140["ITERATION-140 TUI link edits propagate to GitHub Issues frontmatter"]
  RFC_037["RFC-037 GitHub Issues Document Store"]
  STORY_098["STORY-098 GitHub Issues TUI integration"]
  STORY_098 -->|implements| RFC_037
  ITERATION_123 -->|implements| STORY_098
  ITERATION_135 -->|implements| STORY_098
  ITERATION_140 -->|implements| STORY_098
  style STORY_098 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-098-github-issues-tui-integration.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-098-github-issues-tui-integration.md) · mirror, do not edit here</sub>
