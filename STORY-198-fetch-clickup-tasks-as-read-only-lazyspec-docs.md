# STORY-198 — Fetch ClickUp tasks as read-only lazyspec docs

🟢 `complete` · [[story|Stories]] · 2026-07-05 · unknown · edited 2026-07-10

> **Implements** [[RFC-056|RFC-056-clickup-store]] ClickUp store 🟢

As a developer, I bind a lazyspec type to a ClickUp List and fetch its tasks as read-only structured docs, so ClickUp-tracked work enters lazyspec's --json pipeline.

Implements [[RFC-056|RFC-056-clickup-store]] (ClickUp store). Journey step: discover. This is the walking skeleton: thinnest end-to-end read-only slice.

## Acceptance criteria

- Given a type configured with `clickup_list_id` and a valid token, when I run `lazyspec fetch`, then each task in the bound List materializes to `.lazyspec/cache/<type>/<ID>.md` with the same cache file shape as github-issues docs.
- Given a fetched task, then the doc `status` is the raw ClickUp status string verbatim (no local mapping table), and `priority`/`estimate`/`due` are read from ClickUp's native task fields (priority enum, `time_estimate` in ms, `due_date` epoch ms).
- Given the bound List, then the type's effective lifecycle states are populated from the List's status set at sync time, with no local edges or gating (same posture `ticket` takes with empty lifecycle).
- Given fetched docs, when I run `status --json` and `show <ID> --json`, then they behave identically to github-issues docs, including freshness/staleness handling.

## Enabler acceptance criteria ([[RFC-056|RFC-056-clickup-store]] story 0 — dispatch registry refactor, folded here)

- Given the new backend, then `ClickupTasksStore` registers under `StoreBackend::ClickupTasks` in a non-generic dispatch registry, and `dispatch_for_type`'s closed generic match is replaced by a registry lookup.
- Given the refactor, then each existing backend (`GithubIssuesStore`/`GithubMilestonesStore`/`GithubProjectsStore`/`GitRefStore`) holds a boxed trait-object client internally instead of a generic client param, with no behavior change and existing tests passing unmodified.

## Non-functional

- New `TaskMap` at `.lazyspec/task-map.json` mirrors `IssueMap`'s shape; reuses `CacheLock` and `write_cache_file`/`write_cache_parent`/`write_cache_child` unchanged.

---

## Relations

**Implemented by** — 5/5 complete

- 🟢 [[ITERATION-274|ITERATION-274-dispatch-registry-refactor-boxed-store-clients]] Dispatch registry refactor: boxed store clients
- 🟢 [[ITERATION-276|ITERATION-276-clickuptasksstore-read-path-materialize-tasks-to-cache]] ClickupTasksStore read path: materialize tasks to cache
- 🟢 [[ITERATION-277|ITERATION-277-populate-type-lifecycle-from-bound-list-status-set]] Populate type lifecycle from bound List status set
- 🟢 [[ITERATION-280|ITERATION-280-tui-background-poll-refreshes-clickup-tasks-store-github-parity]] TUI background poll refreshes clickup-tasks store (github parity)
- 🟢 [[ITERATION-281|ITERATION-281-clickup-fetch-requests-markdown-description-not-plaintext]] clickup fetch requests markdown description not plaintext

**Implements**

- 🟢 [[RFC-056|RFC-056-clickup-store]] ClickUp store

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_274["ITERATION-274 Dispatch registry refactor: boxed store clients"]
  ITERATION_276["ITERATION-276 ClickupTasksStore read path: materialize tasks to cache"]
  ITERATION_277["ITERATION-277 Populate type lifecycle from bound List status set"]
  ITERATION_280["ITERATION-280 TUI background poll refreshes clickup-tasks store (github parity)"]
  ITERATION_281["ITERATION-281 clickup fetch requests markdown description not plaintext"]
  RFC_056["RFC-056 ClickUp store"]
  STORY_198["STORY-198 Fetch ClickUp tasks as read-only lazyspec docs"]
  STORY_198 -->|implements| RFC_056
  ITERATION_274 -->|implements| STORY_198
  ITERATION_276 -->|implements| STORY_198
  ITERATION_277 -->|implements| STORY_198
  ITERATION_280 -->|implements| STORY_198
  ITERATION_281 -->|implements| STORY_198
  style STORY_198 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-198-fetch-clickup-tasks-as-read-only-lazyspec-docs.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/stories/STORY-198-fetch-clickup-tasks-as-read-only-lazyspec-docs.md) · mirror, do not edit here</sub>
