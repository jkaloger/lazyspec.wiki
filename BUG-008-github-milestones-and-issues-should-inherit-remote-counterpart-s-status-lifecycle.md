# BUG-008 — GitHub milestones and issues should inherit remote counterpart's status lifecycle

⚪ `triaged` · [[bug|BUGs]] · 2026-07-18 · unknown · edited 2026-07-18

> **Related to** [[BUG-007|BUG-007-github-backed-types-with-custom-lifecycles-still-derive-draft-at-birth]] GitHub-backed types with custom lifecycles still derive draft at birth ⚪

## Summary

GitHub-backed docs (issues, milestones) carry lazyspec-local lifecycles disconnected from the remote's own state. An issue's open/closed (and issue-type/project state) and a milestone's open/closed should drive — or at least map into — the doc's lifecycle, instead of lazyspec tracking a parallel status that can disagree with the remote.

## Reproduction

1. github-issues-backed type; close the issue on GitHub.
2. Doc's lazyspec status unchanged (still draft/review/etc.).
3. Milestone likewise: closed milestone stays wherever its local status was.

## Expected

Remote counterpart's state is the source of truth for github-backed lifecycles: open/closed inherited on sync, transitions pushed back where lazyspec initiates them.

## Actual

Local status model derived at birth (see [[BUG-007|BUG-007-github-backed-types-with-custom-lifecycles-still-derive-draft-at-birth]]) and maintained independently of remote state.

## Fix direction

Define a lifecycle mapping per github-backed type (remote state → lifecycle state), apply on sync both directions. Resolve alongside [[BUG-007|BUG-007-github-backed-types-with-custom-lifecycles-still-derive-draft-at-birth]] — one status-model rework.

---

## Relations

**Related to**

- ⚪ [[BUG-007|BUG-007-github-backed-types-with-custom-lifecycles-still-derive-draft-at-birth]] GitHub-backed types with custom lifecycles still derive draft at birth
- 🟢 [[ITERATION-318|ITERATION-318-sync-inherits-remote-issue-milestone-open-closed-into-lifecycle]] Sync inherits remote issue/milestone open-closed into lifecycle
- 🟢 [[ITERATION-319|ITERATION-319-terminal-state-transition-closes-remote-issue-milestone]] Terminal-state transition closes remote issue/milestone
- 🟢 [[STORY-223|STORY-223-github-backed-docs-inherit-remote-status]] GitHub-backed docs inherit remote status
- 🟢 [[STORY-224|STORY-224-remote-backed-types-inherit-their-store-s-canonical-lifecycle]] Remote-backed types inherit their store's canonical lifecycle

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_007["BUG-007 GitHub-backed types with custom lifecycles still derive draft at birth"]
  BUG_008["BUG-008 GitHub milestones and issues should inherit remote counterpart's status lifecycle"]
  ITERATION_318["ITERATION-318 Sync inherits remote issue/milestone open-closed into lifecycle"]
  ITERATION_319["ITERATION-319 Terminal-state transition closes remote issue/milestone"]
  STORY_223["STORY-223 GitHub-backed docs inherit remote status"]
  STORY_224["STORY-224 Remote-backed types inherit their store's canonical lifecycle"]
  BUG_008 -->|related-to| BUG_007
  ITERATION_318 -->|related-to| BUG_008
  ITERATION_319 -->|related-to| BUG_008
  STORY_223 -->|related-to| BUG_008
  STORY_224 -->|related-to| BUG_008
  style BUG_008 stroke-width:3px
```

</details>

<sub>Source: [docs/bugs/BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/bugs/BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle.md) · mirror, do not edit here</sub>
