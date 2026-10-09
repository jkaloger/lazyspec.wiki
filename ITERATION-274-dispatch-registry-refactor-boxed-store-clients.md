# ITERATION-274 — Dispatch registry refactor: boxed store clients

🟢 `complete` · [[iteration|Iterations]] · 2026-07-05 · unknown · edited 2026-07-10

> **Implements** [[STORY-198|STORY-198-fetch-clickup-tasks-as-read-only-lazyspec-docs]] Fetch ClickUp tasks as read-only lazyspec docs 🟢
>
> **Blocks** [[ITERATION-276|ITERATION-276-clickuptasksstore-read-path-materialize-tasks-to-cache]] ClickupTasksStore read path: materialize tasks to cache 🟢

Objective: swap dispatch_for_type generic match for a non-generic StoreBackend registry; each backend holds a boxed trait-object client.

Refs: [[RFC-056|RFC-056-clickup-store]] Design section Store dispatch refactor; store_dispatch.rs:1855 dispatch_for_type; backends GithubIssuesStore, GithubMilestonesStore, GithubProjectsStore, GitRefStore; DocumentStore trait (4 methods, object-safe).

Satisfies: [[STORY-198|STORY-198-fetch-clickup-tasks-as-read-only-lazyspec-docs]] enabler ACs (registry lookup + boxed client).

Tasks:
1. Each backend struct drops its generic client param, holds a boxed client (Box dyn GhClient / Box dyn GitRefClient) internally.
2. dispatch_for_type becomes a non-generic registry keyed by StoreBackend, built once at startup.
3. Fix call sites that constructed the generic dispatch (CLI commands, TUI).
4. Existing backend tests stay unmodified and green.

Out of scope: no ClickupTasks backend; no ClickupClient; zero behavior change; DocumentStore trait untouched.

Principles: pure mechanical port (RFC risk note demands story 0 land + review independently). Project CLAUDE conventions.

AC:
- Given the refactor is done, when cargo test runs, then existing backend tests pass unmodified.
- Given each backend, then it holds a boxed trait-object client and has no generic client param.
- Given dispatch_for_type, then it is a non-generic registry lookup keyed by StoreBackend and the generic match is gone.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-269|ITERATION-269-setup-clickup-command-global-credential-file]] setup clickup command + global credential file

**Blocks**

- 🟢 [[ITERATION-276|ITERATION-276-clickuptasksstore-read-path-materialize-tasks-to-cache]] ClickupTasksStore read path: materialize tasks to cache

**Implements**

- 🟢 [[STORY-198|STORY-198-fetch-clickup-tasks-as-read-only-lazyspec-docs]] Fetch ClickUp tasks as read-only lazyspec docs

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_269["ITERATION-269 setup clickup command + global credential file"]
  ITERATION_274["ITERATION-274 Dispatch registry refactor: boxed store clients"]
  ITERATION_276["ITERATION-276 ClickupTasksStore read path: materialize tasks to cache"]
  STORY_198["STORY-198 Fetch ClickUp tasks as read-only lazyspec docs"]
  ITERATION_274 -->|implements| STORY_198
  ITERATION_274 -->|blocks| ITERATION_276
  ITERATION_269 -->|blocks| ITERATION_274
  style ITERATION_274 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-274-dispatch-registry-refactor-boxed-store-clients.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/iterations/ITERATION-274-dispatch-registry-refactor-boxed-store-clients.md) · mirror, do not edit here</sub>
