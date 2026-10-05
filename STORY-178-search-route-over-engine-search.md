# STORY-178 — Search route over engine search

🟢 `complete` · [[story|Stories]] · 2026-06-30 · jkaloger · edited 2026-07-01

> **Implements** [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] ~~Read-only web view for lazyspec docs~~ ⚫

## Context

[[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] calls for a search route that reuses the same engine search backing `lazyspec search`. This story renders `GET /search?q=` over that engine API, returning a result fragment suitable for htmx so the document list can search-as-you-type. No new search semantics; the web layer is a thin adapter over the engine's existing search. Depends on [[STORY-176|STORY-176-serve-skeleton-feature-flag-axum-server-arc-store-document-list]].

## Acceptance Criteria

- **Given** a fixture project and a query `<term>`
  **When** `GET /search?q=<term>` is requested
  **Then** the ordered list of document ids in the response equals the ordered ids returned by the engine search backing `lazyspec search` for the same `<term>` (golden comparison against the CLI output).

- **Given** the document list page
  **When** the user types in the search box
  **Then** htmx issues `GET /search?q=` and replaces the result region in place as the query changes, without a full page reload.

- **Given** an empty `q` parameter
  **When** `GET /search?q=` is requested
  **Then** the route returns the full unfiltered document list (the same content as `GET /`'s list region), not an error.

- **Given** a query matching no documents
  **When** the search runs
  **Then** the response renders an empty-result state.

## Scope

### In Scope

- `GET /search?q=` route over the engine search API.
- htmx wiring from the list page search input to the route.
- Result fragment template reusing the list-row rendering from [[STORY-176|STORY-176-serve-skeleton-feature-flag-axum-server-arc-store-document-list]].
- Empty-query and no-match handling.

### Out of Scope

- Any change to engine search semantics or ranking.
- Faceted/advanced filters beyond the status/tag filters of [[STORY-176|STORY-176-serve-skeleton-feature-flag-axum-server-arc-store-document-list]].
- Full-text indexing or a search backend (engine search is reused as-is).

---

## Relations

**Blocked by**

- 🟢 [[STORY-176|STORY-176-serve-skeleton-feature-flag-axum-server-arc-store-document-list]] serve skeleton: feature flag, axum server, Arc<Store>, document list

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-240|ITERATION-240-search-route-over-engine-search]] Search route over engine search

**Implements**

- ⚫ [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] ~~Read-only web view for lazyspec docs~~

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_240["ITERATION-240 Search route over engine search"]
  RFC_052["RFC-052 Read-only web view for lazyspec docs"]
  STORY_176["STORY-176 serve skeleton: feature flag, axum server, Arc<Store>, document list"]
  STORY_178["STORY-178 Search route over engine search"]
  STORY_178 -->|implements| RFC_052
  ITERATION_240 -->|implements| STORY_178
  STORY_176 -->|blocks| STORY_178
  style STORY_178 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-178-search-route-over-engine-search.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-178-search-route-over-engine-search.md) · mirror, do not edit here</sub>
