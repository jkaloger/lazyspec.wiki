# STORY-179 — Lift flatten_forest/compare_siblings into engine; GET /graph tree render

🟢 `complete` · [[story|Stories]] · 2026-06-30 · jkaloger · edited 2026-07-01

> **Implements** [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] ~~Read-only web view for lazyspec docs~~ ⚫

## Context

[[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] renders the relationship graph as a topologically-sorted tree mirroring the TUI's graph. Today that ordering is built in two stages: `resolve_forest`/`topo_order` already live in `engine/context.rs` (reusable), but `flatten_forest`/`compare_siblings` (DFS flatten + sibling sort) are trapped in `tui/state/graph.rs`. To render the same ordering in HTML without `web -> tui`, this story lifts that logic into `engine` so TUI and web consume one ordering implementation -- the second concrete consumer that justifies the move (convention principle 6). It then adds `GET /graph` walking the ordered nodes into a nested tree. Depends on [[STORY-176|STORY-176-serve-skeleton-feature-flag-axum-server-arc-store-document-list]].

**The lift is not just two functions.** `flatten_forest` returns `Vec<GraphNode>` (today defined in `tui/state/app.rs`) and both functions take a sort descriptor (`GraphSort`/`SortKey` in `tui/state/graph.rs`). Those types must move into `engine` alongside the functions, or AC1 ("no TUI dependency") is unsatisfiable. The TUI then re-imports the moved types and functions. This story makes that type relocation explicit and in scope.

The move must be behavior-preserving: the TUI re-points at the moved code with no change to its rendered ordering, verified by the existing graph ordering tests relocating with the functions.

## Acceptance Criteria

- **Given** `flatten_forest`/`compare_siblings` and the types they touch (`GraphNode`, `GraphSort`, `SortKey`) currently in `tui/`
  **When** the refactor completes
  **Then** all of them live in `engine::graph` with no dependency on any `tui` type, and `engine::graph` compiles without the `tui` module.

- **Given** the moved functions and types
  **When** the TUI builds its graph view
  **Then** it imports them from `engine::graph` and renders the same node ordering as before the move.

- **Given** the graph ordering tests currently in `tui/state/graph.rs`
  **When** the functions move to `engine`
  **Then** those tests move with them, run against `engine::graph`, and pass unchanged.

- **Given** a document graph containing a diamond (a node reachable by two paths)
  **When** `GET /graph` renders
  **Then** the shared node is rendered without duplicate-subtree recursion (it may appear as a plain row on the second branch, but its subtree is not re-emitted), matching the TUI.

- **Given** a document graph containing a cycle (including a rootless cyclic component)
  **When** `GET /graph` renders
  **Then** the render terminates, every node appears exactly once, and the back-edge is dropped per the existing ordering logic.

- **Given** a running `serve` instance
  **When** a client requests `GET /graph`
  **Then** the response renders the graph as a topologically-sorted nested `<ul>` tree, ordered by `GraphSort::default()` (the static web view uses the default sort, since it has no interactive sort control), matching the TUI's default-sort ordering.

- **Given** the `web` module
  **When** its imports are inspected
  **Then** it reaches the ordering logic through `engine`, never through `tui`.

## Scope

### In Scope

- Move `flatten_forest`, `compare_siblings`, and the types they depend on (`GraphNode`, `GraphSort`, `SortKey`) from `tui/` into `engine::graph`.
- Relocate the existing graph ordering tests alongside the functions.
- Re-point the TUI at the moved code (pure refactor, no behavior change).
- `GET /graph` route rendering the ordered nodes as a nested `<ul>` tree using `GraphSort::default()`.
- `askama` template for the tree view.

### Out of Scope

- Any change to graph ordering semantics (Kahn's algorithm, diamond/cycle handling, sibling comparison rules stay identical).
- `resolve_forest`/`topo_order` -- already in engine, reused unchanged.
- Interactive sort selection on the web `/graph` view (default sort only; interactive sort stays a TUI concern).
- Mermaid/diagram rendering of the graph (tree is plain nested lists).

---

## Relations

**Blocked by**

- 🟢 [[STORY-176|STORY-176-serve-skeleton-feature-flag-axum-server-arc-store-document-list]] serve skeleton: feature flag, axum server, Arc<Store>, document list

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-237|ITERATION-237-lift-graph-flatten-sort-into-engine-get-graph-tree-render]] Lift graph flatten/sort into engine; GET /graph tree render

**Implements**

- ⚫ [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] ~~Read-only web view for lazyspec docs~~

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_237["ITERATION-237 Lift graph flatten/sort into engine; GET /graph tree render"]
  RFC_052["RFC-052 Read-only web view for lazyspec docs"]
  STORY_176["STORY-176 serve skeleton: feature flag, axum server, Arc<Store>, document list"]
  STORY_179["STORY-179 Lift flatten_forest/compare_siblings into engine; GET /graph tree render"]
  STORY_179 -->|implements| RFC_052
  ITERATION_237 -->|implements| STORY_179
  STORY_176 -->|blocks| STORY_179
  style STORY_179 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-179-lift-flatten-forest-compare-siblings-into-engine-get-graph-tree-render.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/stories/STORY-179-lift-flatten-forest-compare-siblings-into-engine-get-graph-tree-render.md) · mirror, do not edit here</sub>
