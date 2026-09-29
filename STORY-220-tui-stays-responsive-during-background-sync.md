# STORY-220 — TUI stays responsive during background sync

🟢 `complete` · [[story|Stories]] · 2026-07-17 · agent · edited 2026-07-18

> **Related to** [[BUG-001|BUG-001-opening-editor-from-the-tui-stalls-30s-on-linux]] Opening $EDITOR from the TUI stalls ~30s on Linux ⚪

## Value

As a TUI user, background sync never blocks the UI thread — opening $EDITOR or navigating is instant even while a slow remote syncs ([[BUG-001|BUG-001-opening-editor-from-the-tui-stalls-30s-on-linux]]).

## Acceptance Criteria

- AC1: no code path holds the shared store mutex across network I/O that the UI thread also locks; sync builds a snapshot and swaps under a short lock, or UI-thread lock attempts are non-blocking (`try_lock` + retry next tick).
- AC2: `git fetch`/`gh` subprocess calls in the sync path have timeouts.
- AC3: $EDITOR values with arguments (`code --wait`) spawn correctly (whitespace split).
- AC4: regression test: editor request proceeds while a fake store holds the lock.

## Out of scope

Reworking the poll scheduler; async runtime adoption.

---

## Relations

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-311|ITERATION-311-non-blocking-store-locks-on-the-tui-thread-and-editor-arg-parsing]] Non-blocking store locks on the TUI thread and editor arg parsing

**Related to**

- ⚪ [[BUG-001|BUG-001-opening-editor-from-the-tui-stalls-30s-on-linux]] Opening $EDITOR from the TUI stalls ~30s on Linux

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_001["BUG-001 Opening $EDITOR from the TUI stalls ~30s on Linux"]
  ITERATION_311["ITERATION-311 Non-blocking store locks on the TUI thread and editor arg parsing"]
  STORY_220["STORY-220 TUI stays responsive during background sync"]
  STORY_220 -->|related-to| BUG_001
  ITERATION_311 -->|implements| STORY_220
  style STORY_220 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-220-tui-stays-responsive-during-background-sync.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/stories/STORY-220-tui-stays-responsive-during-background-sync.md) · mirror, do not edit here</sub>
