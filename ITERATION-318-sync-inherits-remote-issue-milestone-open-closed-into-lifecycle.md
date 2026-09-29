# ITERATION-318 — Sync inherits remote issue/milestone open-closed into lifecycle

🟢 `complete` · [[iteration|Iterations]] · 2026-07-18 · unknown · edited 2026-07-18

> **Implements** [[STORY-223|STORY-223-github-backed-docs-inherit-remote-status]] GitHub-backed docs inherit remote status 🟢
>
> **Related to** [[BUG-008|BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle]] GitHub milestones and issues should inherit remote counterpart's status lifecycle ⚪
>
> **Blocks** [[ITERATION-319|ITERATION-319-terminal-state-transition-closes-remote-issue-milestone]] Terminal-state transition closes remote issue/milestone 🟢

## Objective

Sync maps remote issue/milestone open/closed → type first-active/terminal lifecycle state (read direction). Fixes [[BUG-008|BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle]] read half.

## Satisfies

[[STORY-223|STORY-223-github-backed-docs-inherit-remote-status]] AC1, AC3, AC4. AC2 (write-through close) deferred → sibling iteration (see Out of scope).

## Context

- Layer: engine only (src/engine) — sync + github-backed status derivation.
- Bug: github-backed docs carry lazyspec-local lifecycle disconnected from remote; closed issue/milestone stays at local status ([[BUG-008|BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle]]). Remote is source of truth.
- Mapping (AC1, default open/closed binary this slice): remote `open` → type first ACTIVE lifecycle state; remote `closed` → type TERMINAL lifecycle state. Custom lifecycles use their own first-active/terminal.
- Builds on [[ITERATION-317|ITERATION-317-github-backed-docs-seed-first-lifecycle-state-at-birth]] birth-state seeding (same status-model code) → blocked-by it.

## Tasks

1. Test-first: engine test — synced issue `open` → doc status == first active state; issue `closed` → terminal state. Milestone open/closed likewise. Custom-lifecycle type uses its own states. fs/git-ref types untouched (AC4).
2. Define remote-state → lifecycle-state mapping per github-backed type (first-active / terminal derivation from `TypeDef.lifecycle.states`).
3. Apply mapping on sync read path for issues AND milestones → remote transition (issue closed on GitHub) surfaces after sync/TUI poll w/o local edits (AC3).
4. Guard fs/git-ref stores: no lifecycle override (AC4).

## Out of scope

- AC2 write-through: lazyspec transition into terminal closing remote → sibling iteration (blocked-by this).
- Per-state custom mapping config (open/closed binary only).
- ClickUp lifecycle inheritance.

## Principles/conventions

- CLAUDE.md: engine no I/O assumptions; reuse [[ITERATION-317|ITERATION-317-github-backed-docs-seed-first-lifecycle-state-at-birth]] status-model, one rework for [[BUG-007|BUG-007-github-backed-types-with-custom-lifecycles-still-derive-draft-at-birth]]+[[BUG-008|BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle]]. TUI/CLI sync consumers must reflect inherited status.

## Verification

Close issue on GitHub → `sync` → doc status == terminal state. fs/git-ref unaffected. `cargo test`.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-317|ITERATION-317-github-backed-docs-seed-first-lifecycle-state-at-birth]] GitHub-backed docs seed first lifecycle state at birth

**Blocks**

- 🟢 [[ITERATION-319|ITERATION-319-terminal-state-transition-closes-remote-issue-milestone]] Terminal-state transition closes remote issue/milestone

**Implements**

- 🟢 [[STORY-223|STORY-223-github-backed-docs-inherit-remote-status]] GitHub-backed docs inherit remote status

**Related to**

- ⚪ [[BUG-008|BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle]] GitHub milestones and issues should inherit remote counterpart's status lifecycle

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_008["BUG-008 GitHub milestones and issues should inherit remote counterpart's status lifecycle"]
  ITERATION_317["ITERATION-317 GitHub-backed docs seed first lifecycle state at birth"]
  ITERATION_318["ITERATION-318 Sync inherits remote issue/milestone open-closed into lifecycle"]
  ITERATION_319["ITERATION-319 Terminal-state transition closes remote issue/milestone"]
  STORY_223["STORY-223 GitHub-backed docs inherit remote status"]
  ITERATION_318 -->|implements| STORY_223
  ITERATION_318 -->|related-to| BUG_008
  ITERATION_318 -->|blocks| ITERATION_319
  ITERATION_317 -->|blocks| ITERATION_318
  style ITERATION_318 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-318-sync-inherits-remote-issue-milestone-open-closed-into-lifecycle.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/iterations/ITERATION-318-sync-inherits-remote-issue-milestone-open-closed-into-lifecycle.md) · mirror, do not edit here</sub>
