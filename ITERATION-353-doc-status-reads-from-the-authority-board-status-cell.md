# ITERATION-353 — Doc status reads from the authority board Status cell

🟢 `complete` · [[iteration|Iterations]] · 2026-08-04 · jkaloger · edited 2026-08-05

> **Implements** [[STORY-248|STORY-248-board-status-as-the-lifecycle-authority-for-a-github-issues-type]] Board Status as the lifecycle authority for a github-issues type 🟢
>
> **Blocks** [[ITERATION-354|ITERATION-354-fetch-adds-non-member-docs-to-the-authority-board]] Fetch adds non-member docs to the authority board 🟢
>
> **Blocks** [[ITERATION-355|ITERATION-355-update-status-writes-through-to-the-board-status-cell]] update --status writes through to the board Status cell 🟢

## Objective

A member doc's status comes from its authority-board `Status` cell, not from issue open/closed.

## Satisfies

[[STORY-248|STORY-248-board-status-as-the-lifecycle-authority-for-a-github-issues-type]] AC2, AC3, AC9, AC11.

## Context

- Story + AC text: [[STORY-248|STORY-248-board-status-as-the-lifecycle-authority-for-a-github-issues-type]]. Blocked by ITERATION for AC1/AC8 (lifecycle must exist first).
- Existing status derivation to branch: `src/engine/issue_cache.rs:226`, `:394` (`effective_lifecycle()` → first-active / terminal from open/closed).
- Per-board field values already read as `PROJECT-n.<field>` attrs: [[STORY-162|STORY-162-per-board-project-field-attributes]].
- Warning channel: `outcome.warnings`, printed at `src/cli/fetch.rs:210`.
- Conventions: `DICTUM-004-testing.md`, `DICTUM-006-cli-patterns.md`.
- Touch: `src/engine/issue_cache.rs`, `src/engine/store_dispatch.rs` (github issue sync sites), `src/cli/fetch.rs` (warning plumbing).

## Changes

1. In the issue-cache status derivation, branch on `status_authority`: when set, status = the doc's `Status` cell for the authority board, lowercased via `Status::new`. When unset, current open/closed path unchanged.
2. Source the cell from the `PROJECT-n.Status` value [[STORY-162|STORY-162-per-board-project-field-attributes]] already reads — do not add a second read path.
3. Empty cell → leave status unset; emit an `outcome.warnings` entry naming the doc. Write nothing to the board.
4. Non-authority boards: leave their `Status` as a plain `PROJECT-n.Status` attribute. Only the nominated board feeds status.

## Test Plan

- AC2: member doc, cell `In Progress` → status `in progress`. Assert it is NOT derived from issue open/closed (fake reports a *closed* issue sitting in `In Progress`; status stays `in progress` — this is the drift the story exists to remove).
- AC3: member doc, empty cell → status unset, warning names the doc, zero mutations issued against the board.
- AC9: doc on authority board + a second board that also has `Status` → only the authority board drives status; the other surfaces as `PROJECT-n.Status` attr.
- AC11: warning present in `fetch --json`.

## Notes

- Warning reaches `--json` and stderr now. Routing to the TUI warnings panel is [[STORY-163|STORY-163-route-fetch-warnings-to-the-tui-warnings-panel]] (`draft`) — not a dependency of this slice.
- Non-member docs are out of scope here; whatever they resolve to is settled in the AC4 iteration. Do not add an open/closed fallback — the story forbids two disjoint lifecycles on one type.
- Status stays lowercased end to end. No display-casing work ([[ADR-023|ADR-023-status-as-validated-newtype-over-a-per-type-dag]]).

## Out of scope

- Adding non-member docs to the board (AC4).
- `update --status` write-through, offline rejection, no-coupling assertion (AC5, AC6, AC7).
- Config key, derive, persist, validate conflict (prior iteration).

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-352|ITERATION-352-status-authority-config-key-and-board-derived-lifecycle]] status_authority config key and board-derived lifecycle

**Blocks**

- 🟢 [[ITERATION-354|ITERATION-354-fetch-adds-non-member-docs-to-the-authority-board]] Fetch adds non-member docs to the authority board
- 🟢 [[ITERATION-355|ITERATION-355-update-status-writes-through-to-the-board-status-cell]] update --status writes through to the board Status cell

**Implements**

- 🟢 [[STORY-248|STORY-248-board-status-as-the-lifecycle-authority-for-a-github-issues-type]] Board Status as the lifecycle authority for a github-issues type

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_352["ITERATION-352 status_authority config key and board-derived lifecycle"]
  ITERATION_353["ITERATION-353 Doc status reads from the authority board Status cell"]
  ITERATION_354["ITERATION-354 Fetch adds non-member docs to the authority board"]
  ITERATION_355["ITERATION-355 update --status writes through to the board Status cell"]
  STORY_248["STORY-248 Board Status as the lifecycle authority for a github-issues type"]
  ITERATION_353 -->|implements| STORY_248
  ITERATION_353 -->|blocks| ITERATION_354
  ITERATION_353 -->|blocks| ITERATION_355
  ITERATION_352 -->|blocks| ITERATION_353
  style ITERATION_353 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-353-doc-status-reads-from-the-authority-board-status-cell.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/iterations/ITERATION-353-doc-status-reads-from-the-authority-board-status-cell.md) · mirror, do not edit here</sub>
