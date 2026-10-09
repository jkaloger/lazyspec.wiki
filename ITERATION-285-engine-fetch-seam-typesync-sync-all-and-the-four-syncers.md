# ITERATION-285 — Engine fetch seam: TypeSync, sync_all, and the four syncers

🟢 `complete` · [[iteration|Iterations]] · 2026-07-09 · jkaloger · edited 2026-07-10

> **Implements** [[STORY-202|STORY-202-unify-fetch-behind-an-engine-sync-all-and-migrate-the-cli]] Unify fetch behind an engine sync_all and migrate the CLI 🟢
>
> **Blocks** [[ITERATION-286|ITERATION-286-migrate-the-fetch-cli-onto-sync-all]] Migrate the fetch CLI onto sync_all 🟢
>
> **Blocks** [[ITERATION-287|ITERATION-287-migrate-the-tui-background-poll-onto-sync-all]] Migrate the TUI background poll onto sync_all 🟢

## Objective

Introduce the engine fetch seam — `TypeSync` contract, borrowed `SyncContext`, `SyncOutcome`, `Syncers`, and a never-aborting `sync_all` that dispatches over `match StoreBackend` — plus all four syncers, driven entirely at the engine level by the existing client fakes.

## Context

- Story + ACs: [[STORY-202|STORY-202-unify-fetch-behind-an-engine-sync-all-and-migrate-the-cli]] (the engine-side ACs; see Satisfies).
- Design (module layout, `TypeSync` contract, `SyncContext`/`GhMaps`/`ClickupMaps`, `SyncOutcome`, `Syncers`, `sync_all` dispatch + ordering + error model): [[RFC-057|RFC-057-store-agnostic-unified-fetch-behind-a-typesync-trait]] §"Design" (`TypeSync` contract + borrowed `SyncContext`, Dispatch, Errors, Save, Layering) and §"Interfaces".
- Conventions/dictums that govern the work: CONVENTION, [[DICTUM-002|DICTUM-002-trait-usage]] (Trait Usage — why `TypeSync` stays non-`dyn`), [[DICTUM-003|DICTUM-003-module-structure]] (Module Structure — engine holds no I/O assumptions; clients injected), [[DICTUM-004|DICTUM-004-testing]] (Testing — drive syncers through existing client seams with fakes).
- Wrapped unchanged (do not rewrite): `engine::milestone_cache::fetch_milestones`, `engine::issue_cache::IssueCache::fetch_all`, `engine::clickup_cache::fetch_tasks` / `fetch_lifecycle_and_colors`, `engine::store_dispatch::inject_project_fields_for_meta` / `write_cache_file`.
- Relocate: `fetch_git_ref_type` (currently `src/cli/fetch.rs:360`, returns CLI-private `TypeSummary`).
- Touch: `src/engine/sync.rs` (new), `src/engine.rs`/`src/engine/mod` (register module), `src/engine/config.rs` (`StoreBackend`, six variants — read only), `src/engine/status_colors.rs` / `issue_map.rs` / `task_map.rs` / `git_ref.rs` (sidecar map + ops types the context borrows and the syncers hold).

## Satisfies

[[STORY-202|STORY-202-unify-fetch-behind-an-engine-sync-all-and-migrate-the-cli]]: ordering constraint (milestones-before-issues, established inside `sync_all`) and the cross-relation resolution AC; project-field injection folded into `GhIssueSync`; the injection-failure → `warning`-not-`error` classification AC (engine records the warning; the exit-zero half is [[ITERATION-286|ITERATION-286-migrate-the-fetch-cli-onto-sync-all]]); ClickUp colour capture to `status-colors.json` and lifecycle returned in the outcome (the `.lazyspec.toml` persist half is [[ITERATION-286|ITERATION-286-migrate-the-fetch-cli-onto-sync-all]]); filesystem / github-projects explicit skip-arm AC; configured-backend-without-a-syncer → `error`-bearing `SyncOutcome` (not panic) AC.

## Tasks

1. Create `src/engine/sync.rs` and register it; define `SyncContext<'a>`, `GhMaps<'a>`, `ClickupMaps<'a>`, `SyncOutcome`, and the `TypeSync` static (non-`dyn`) trait exactly per [[RFC-057|RFC-057-store-agnostic-unified-fetch-behind-a-typesync-trait]] §"`TypeSync` contract + borrowed `SyncContext`". No `Result` on `sync`; failure lives in `SyncOutcome.error`.
2. Implement `GhMilestoneSync` and `GhIssueSync` wrapping the retained cache fns; fold the project-field injection (body of CLI-only `inject_project_fields_into_cache`) into `GhIssueSync` after `fetch_all`, best-effort per [[RFC-057|RFC-057-store-agnostic-unified-fetch-behind-a-typesync-trait]] (GraphQL failure → `warnings`, cached doc keeps other fields). Both mutate `ctx.gh`.
3. Relocate `fetch_git_ref_type` into `GitRefSync` and have it return `SyncOutcome`; implement `ClickupSync` (`fetch_tasks` + `fetch_lifecycle_and_colors` + `status_colors.set_type`, mutating `ctx.clickup`, returning derived lifecycle in the outcome).
4. Define `Syncers` (per-backend `Option` fields) and `sync_all` per [[RFC-057|RFC-057-store-agnostic-unified-fetch-behind-a-typesync-trait]] §"Dispatch"/§"Errors": fixed backend order (milestones, issues, git-ref, clickup), `match StoreBackend` with explicit Filesystem/GithubProjects skip arms, single-type `filter`, never abort, missing-syncer-for-configured-backend → `error`-bearing outcome.
5. Tests at the engine seam via existing fakes ([[DICTUM-004|DICTUM-004-testing]]): ordering (milestone + issue with a cross relation resolves after `sync_all`); injection failure → warning not error; missing syncer → error not panic; skip arms produce no outcome/no-op.

## Out of scope

- All CLI wiring: `fetch::run` migration, `TypeSummary` removal, `--json` `error` field, exit codes, run-local map save, `persist_clickup_lifecycles`, and the "no fetchable types" message → [[ITERATION-286|ITERATION-286-migrate-the-fetch-cli-onto-sync-all]] ([[STORY-202|STORY-202-unify-fetch-behind-an-engine-sync-all-and-migrate-the-cli]] CLI-surface ACs, incl. the exit-zero-on-warning and `.lazyspec.toml`-persist halves).
- TUI poll migration → [[STORY-203|STORY-203-migrate-the-tui-background-poll-onto-sync-all]].
- Milestone→issue dependency guard ([[RFC-057|RFC-057-store-agnostic-unified-fetch-behind-a-typesync-trait]] Non-goals): `sync_all` does not skip issue fetch on milestone failure.

## Principles/conventions

[[RFC-057|RFC-057-store-agnostic-unified-fetch-behind-a-typesync-trait]] §"Layering ([[DICTUM-003|DICTUM-003-module-structure]] / 004)"; CONVENTION principle 6 (four impls justify the contract); [[DICTUM-002|DICTUM-002-trait-usage]], [[DICTUM-003|DICTUM-003-module-structure]], [[DICTUM-004|DICTUM-004-testing]].

## Verification

`match StoreBackend` in `sync_all` is exhaustive over all six variants with Filesystem/GithubProjects as skip arms (compiler-enforced). The ordering test fails if issue fetch is dispatched before milestone fetch.

---

## Relations

**Blocks**

- 🟢 [[ITERATION-286|ITERATION-286-migrate-the-fetch-cli-onto-sync-all]] Migrate the fetch CLI onto sync_all
- 🟢 [[ITERATION-287|ITERATION-287-migrate-the-tui-background-poll-onto-sync-all]] Migrate the TUI background poll onto sync_all

**Implements**

- 🟢 [[STORY-202|STORY-202-unify-fetch-behind-an-engine-sync-all-and-migrate-the-cli]] Unify fetch behind an engine sync_all and migrate the CLI

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_285["ITERATION-285 Engine fetch seam: TypeSync, sync_all, and the four syncers"]
  ITERATION_286["ITERATION-286 Migrate the fetch CLI onto sync_all"]
  ITERATION_287["ITERATION-287 Migrate the TUI background poll onto sync_all"]
  STORY_202["STORY-202 Unify fetch behind an engine sync_all and migrate the CLI"]
  ITERATION_285 -->|implements| STORY_202
  ITERATION_285 -->|blocks| ITERATION_286
  ITERATION_285 -->|blocks| ITERATION_287
  style ITERATION_285 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-285-engine-fetch-seam-typesync-sync-all-and-the-four-syncers.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/iterations/ITERATION-285-engine-fetch-seam-typesync-sync-all-and-the-four-syncers.md) · mirror, do not edit here</sub>
