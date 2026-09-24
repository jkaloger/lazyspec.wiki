# ITERATION-319 — Terminal-state transition closes remote issue/milestone

🟢 `complete` · [[iteration|Iterations]] · 2026-07-18 · unknown · edited 2026-07-18

> **Implements** [[STORY-223|STORY-223-github-backed-docs-inherit-remote-status]] GitHub-backed docs inherit remote status 🟢
>
> **Related to** [[BUG-008|BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle]] GitHub milestones and issues should inherit remote counterpart's status lifecycle ⚪

## Objective

lazyspec-initiated transition into terminal lifecycle state closes the remote github issue/milestone (write direction, write-through model). Fixes [[BUG-008|BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle]] write half.

## Satisfies

[[STORY-223|STORY-223-github-backed-docs-inherit-remote-status]] AC2. (Read-direction AC1/AC3/AC4 in sibling iteration.)

## Context

- Layer: engine only (src/engine) — github-backed store write path.
- Bug: lazyspec tracks status independently of remote; transitioning a github doc to terminal state does NOT close the remote issue/milestone ([[BUG-008|BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle]]).
- Write-through model: same as body write-through already used for github-backed docs — transition into terminal state → close remote counterpart via GitHub API.
- Terminal state = last/terminal of `TypeDef.lifecycle.states` (mapping defined in read-direction iteration [[ITERATION-318|ITERATION-318-sync-inherits-remote-issue-milestone-open-closed-into-lifecycle]]) → reuse that mapping, blocked-by it.

## Tasks

1. Test-first: engine test — transition github-issue-backed doc into terminal state → remote close invoked (fake/mock GitHub client asserts close call); milestone likewise. Transition into non-terminal state → no close. fs/git-ref → no remote call (AC4 boundary).
2. Hook advance/update terminal-state transition to remote-close through existing github write-through path.
3. Reuse first-active/terminal mapping from [[ITERATION-318|ITERATION-318-sync-inherits-remote-issue-milestone-open-closed-into-lifecycle]] (no duplicate mapping logic).

## Out of scope

- Reopen-on-leave-terminal ([[STORY-223|STORY-223-github-backed-docs-inherit-remote-status]] covers close direction only).
- Read-direction inherit ([[ITERATION-318|ITERATION-318-sync-inherits-remote-issue-milestone-open-closed-into-lifecycle]]).
- Per-state custom mapping config; ClickUp.

## Principles/conventions

- CLAUDE.md: engine no I/O beyond store abstraction; mirror existing body write-through. Single mapping source shared w/ [[ITERATION-318|ITERATION-318-sync-inherits-remote-issue-milestone-open-closed-into-lifecycle]].

## Verification

Advance github-issue doc to terminal state → issue closed on GitHub. Non-terminal transition → no close. `cargo test`.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-318|ITERATION-318-sync-inherits-remote-issue-milestone-open-closed-into-lifecycle]] Sync inherits remote issue/milestone open-closed into lifecycle

**Implements**

- 🟢 [[STORY-223|STORY-223-github-backed-docs-inherit-remote-status]] GitHub-backed docs inherit remote status

**Related to**

- ⚪ [[BUG-008|BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle]] GitHub milestones and issues should inherit remote counterpart's status lifecycle

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_008["BUG-008 GitHub milestones and issues should inherit remote counterpart's status lifecycle"]
  ITERATION_318["ITERATION-318 Sync inherits remote issue/milestone open-closed into lifecycle"]
  ITERATION_319["ITERATION-319 Terminal-state transition closes remote issue/milestone"]
  STORY_223["STORY-223 GitHub-backed docs inherit remote status"]
  ITERATION_319 -->|implements| STORY_223
  ITERATION_319 -->|related-to| BUG_008
  ITERATION_318 -->|blocks| ITERATION_319
  style ITERATION_319 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-319-terminal-state-transition-closes-remote-issue-milestone.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/iterations/ITERATION-319-terminal-state-transition-closes-remote-issue-milestone.md) · mirror, do not edit here</sub>
