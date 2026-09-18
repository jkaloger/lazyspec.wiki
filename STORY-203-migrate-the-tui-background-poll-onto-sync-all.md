# STORY-203 — Migrate the TUI background poll onto sync_all

🟢 `complete` · [[story|Stories]] · 2026-07-09 · jkaloger · edited 2026-07-10

> **Implements** [[RFC-057|RFC-057-store-agnostic-unified-fetch-behind-a-typesync-trait]] Store-agnostic unified fetch behind a TypeSync trait 🟢
>
> **Related to** [[STORY-201|STORY-201-task-status-colours-derived-from-clickup]] Task status colours derived from ClickUp 🟢

## Context

As a TUI user, I want the background poll to refresh through the same `sync_all` the CLI uses, so that ClickUp status colours — plus git-ref refresh and GitHub project fields — appear automatically without me running `lazyspec fetch` by hand.

Today the TUI poll (`event_loop.rs`) refreshes the ClickUp task cache but never writes `status-colors.json`, never refreshes git-ref types, and never injects project fields — so a TUI-only user's ClickUp statuses render `Color::Reset` (the drift bug behind [[STORY-201|STORY-201-task-status-colours-derived-from-clickup]]'s TUI surface). This story migrates the poll thread onto the engine seam built in [[STORY-202|STORY-202-unify-fetch-behind-an-engine-sync-all-and-migrate-the-cli]]. Closing the colour bug and gaining git-ref refresh + project-field injection are free consequences of unification, not separate features.

Supersedes the dropped [[ITERATION-285|ITERATION-285-engine-fetch-seam-typesync-sync-all-and-the-four-syncers]]. Satisfies [[STORY-201|STORY-201-task-status-colours-derived-from-clickup]] on the TUI surface.

## Acceptance Criteria

- **Given** the TUI running with a clickup-tasks type bound to a List with per-status colours
  **When** the background poll fires
  **Then** the poll writes the derived colours to `status-colors.json` (the deliverable of this slice) and, on the next render, ClickUp statuses show their derived hex — no manual `lazyspec fetch` required. (Rendering itself already works per [[ITERATION-284|ITERATION-284-render-clickup-derived-status-colours-in-tui-cli-web]]; this closes the gap that the *poll* never wrote the sidecar.)

- **Given** a configured git-ref type
  **When** the background poll fires
  **Then** its cache refreshes (previously skipped entirely by the poll).

- **Given** a configured github-issues type
  **When** the background poll fires
  **Then** project fields are injected into the cache (previously CLI-only).

- **Given** the edit-push path (`try_push_gh_edit`) and the `gh_issue_map_stale` reload
  **When** a poll runs sharing `GithubIssuesStore.issue_map`
  **Then** both read the one authoritative map — the poll borrows `&mut store.issue_map` into `SyncContext`, no duplicated/drifting copy.

- **Given** a per-type fetch failure during a poll
  **When** it occurs
  **Then** the poll warns-and-continues and folds each outcome's `error` + `warnings` into the existing `CacheRefresh { warnings }` channel (no event-shape change), and never aborts the poll.

- **Given** a poll whose outcomes carry derived lifecycles
  **When** it completes
  **Then** `.lazyspec.toml` is **not** rewritten (a background poll must not mutate tracked config; lifecycle persist stays CLI-only).

## Scope

### In Scope

- Migrate the poll thread onto `sync_all`: lock `shared_gh_store`, borrow `&mut store.issue_map` into a per-poll `SyncContext`, build per-poll ClickUp maps, build/reuse `Syncers`.
- Save through the borrow after `sync_all`: `GithubIssuesStore.issue_map` (owned field, mutated in place) + per-poll `task_map` + **`status_colors`** (the fix).
- Fold every `SyncOutcome` `error` + `warnings` into the existing `CacheRefresh { warnings }` channel (no new event field).
- Remove `event_loop::refresh_clickup_cache` and the bespoke poll-thread fetch loop.

### Out of Scope

- The engine seam itself (built in [[STORY-202|STORY-202-unify-fetch-behind-an-engine-sync-all-and-migrate-the-cli]]; this story only wires the poll to it).
- Lifecycle persist in the poll (deliberate asymmetry — poll never rewrites `.lazyspec.toml`).
- Any renderer change (foreground status colour rendering already correct per [[ITERATION-284|ITERATION-284-render-clickup-derived-status-colours-in-tui-cli-web]]).
- Poll-latency optimization for the new project-field GraphQL cost (TTL / diff-only injection is a bounded follow-up, not this slice).

---

## Relations

**Blocked by**

- 🟢 [[STORY-202|STORY-202-unify-fetch-behind-an-engine-sync-all-and-migrate-the-cli]] Unify fetch behind an engine sync_all and migrate the CLI

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-287|ITERATION-287-migrate-the-tui-background-poll-onto-sync-all]] Migrate the TUI background poll onto sync_all

**Implements**

- 🟢 [[RFC-057|RFC-057-store-agnostic-unified-fetch-behind-a-typesync-trait]] Store-agnostic unified fetch behind a TypeSync trait

**Related to**

- 🟢 [[STORY-201|STORY-201-task-status-colours-derived-from-clickup]] Task status colours derived from ClickUp

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_287["ITERATION-287 Migrate the TUI background poll onto sync_all"]
  RFC_057["RFC-057 Store-agnostic unified fetch behind a TypeSync trait"]
  STORY_201["STORY-201 Task status colours derived from ClickUp"]
  STORY_202["STORY-202 Unify fetch behind an engine sync_all and migrate the CLI"]
  STORY_203["STORY-203 Migrate the TUI background poll onto sync_all"]
  STORY_203 -->|implements| RFC_057
  STORY_203 -->|related-to| STORY_201
  ITERATION_287 -->|implements| STORY_203
  STORY_202 -->|blocks| STORY_203
  style STORY_203 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-203-migrate-the-tui-background-poll-onto-sync-all.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-203-migrate-the-tui-background-poll-onto-sync-all.md) · mirror, do not edit here</sub>
