# STORY-223 — GitHub-backed docs inherit remote status

🟢 `complete` · [[story|Stories]] · 2026-07-18 · unknown · edited 2026-07-18

> **Related to** [[BUG-008|BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle]] GitHub milestones and issues should inherit remote counterpart's status lifecycle ⚪

## Value

As a lazyspec user with github-issues or milestone-backed types, doc status reflects the remote counterpart's state — closed issue/milestone shows closed-equivalent lifecycle state after sync — so lazyspec never disagrees with GitHub about where work stands.

## Acceptance Criteria

- AC1: sync maps remote state → lifecycle state: issue/milestone `open` → type's first active state, `closed` → type's terminal state (default mapping; custom lifecycles use their own first/terminal states).
- AC2: lazyspec-initiated transitions into a terminal state close the remote issue/milestone (write direction, same write-through model as body).
- AC3: transition initiated on the remote (issue closed on GitHub) surfaces after `sync`/TUI poll without local edits.
- AC4: filesystem/git-ref types unaffected.

## Out of scope

- Per-state custom mapping config (open/closed binary only, this slice).
- ClickUp (status colours already derived; full lifecycle inheritance later).

---

## Relations

**Implemented by** — 2/2 complete

- 🟢 [[ITERATION-318|ITERATION-318-sync-inherits-remote-issue-milestone-open-closed-into-lifecycle]] Sync inherits remote issue/milestone open-closed into lifecycle
- 🟢 [[ITERATION-319|ITERATION-319-terminal-state-transition-closes-remote-issue-milestone]] Terminal-state transition closes remote issue/milestone

**Related to**

- ⚪ [[BUG-008|BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle]] GitHub milestones and issues should inherit remote counterpart's status lifecycle
- 🟢 [[ITERATION-324|ITERATION-324-github-milestone-issue-sync-emits-canonical-open-closed-lifecycle]] GitHub milestone/issue sync emits canonical open/closed lifecycle
- 🟢 [[STORY-224|STORY-224-remote-backed-types-inherit-their-store-s-canonical-lifecycle]] Remote-backed types inherit their store's canonical lifecycle

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_008["BUG-008 GitHub milestones and issues should inherit remote counterpart's status lifecycle"]
  ITERATION_318["ITERATION-318 Sync inherits remote issue/milestone open-closed into lifecycle"]
  ITERATION_319["ITERATION-319 Terminal-state transition closes remote issue/milestone"]
  ITERATION_324["ITERATION-324 GitHub milestone/issue sync emits canonical open/closed lifecycle"]
  STORY_223["STORY-223 GitHub-backed docs inherit remote status"]
  STORY_224["STORY-224 Remote-backed types inherit their store's canonical lifecycle"]
  STORY_223 -->|related-to| BUG_008
  ITERATION_318 -->|implements| STORY_223
  ITERATION_319 -->|implements| STORY_223
  ITERATION_324 -->|related-to| STORY_223
  STORY_224 -->|related-to| STORY_223
  style STORY_223 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-223-github-backed-docs-inherit-remote-status.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-223-github-backed-docs-inherit-remote-status.md) · mirror, do not edit here</sub>
