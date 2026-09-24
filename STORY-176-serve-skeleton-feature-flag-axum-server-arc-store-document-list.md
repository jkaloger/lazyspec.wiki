# STORY-176 — serve skeleton: feature flag, axum server, Arc<Store>, document list

🟢 `complete` · [[story|Stories]] · 2026-06-30 · jkaloger · edited 2026-07-01

> **Implements** [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] ~~Read-only web view for lazyspec docs~~ ⚫
>
> **Blocks** [[STORY-177|STORY-177-document-page-frontmatter-header-markdown-to-html-ref-expansion]] Document page: frontmatter header, markdown-to-HTML, @ref expansion 🟢
>
> **Blocks** [[STORY-178|STORY-178-search-route-over-engine-search]] Search route over engine search 🟢
>
> **Blocks** [[STORY-179|STORY-179-lift-flatten-forest-compare-siblings-into-engine-get-graph-tree-render]] Lift flatten_forest/compare_siblings into engine; GET /graph tree render 🟢
>
> **Blocks** [[STORY-180|STORY-180-github-deep-links-repo-coordinates-engine-github-url-per-backend]] GitHub deep-links: repo coordinates + engine::github_url per backend 🟢
>
> **Blocks** [[STORY-181|STORY-181-github-oauth-read-gate-membership-check-session-cookies-flip-bind-to-hosted]] GitHub OAuth read gate, membership check, session cookies; flip bind to hosted 🟢

## Context

[[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] adds a read-only web view for lazyspec documents behind a `web` cargo feature. This story is the foundational slice: it stands up the `lazyspec serve` subcommand, the feature-gated async stack (`tokio` + `axum`), the shared `Arc<Store>`, and the first route -- `GET /` rendering a filterable document list. It deliberately ships without authentication and binds to loopback only; auth and hosted bind arrive in [[STORY-181|STORY-181-github-oauth-read-gate-membership-check-session-cookies-flip-bind-to-hosted]]. Every other web story (177-180) depends on this skeleton existing, so it precedes all of them.

The constraints are load-bearing: the async stack must be absent from default builds (no `tokio`/`axum` without `--features web`), and the `web` module depends only on `engine`, never on `cli` or `tui` (convention principle 3).

## Acceptance Criteria

- **Given** a default build (`cargo build` with no `--features web`)
  **When** the binary is compiled
  **Then** no async runtime or HTTP dependency (`tokio`, `axum`) is linked, and no `serve` subcommand is present.

- **Given** a build with `--features web`
  **When** the user runs `lazyspec serve`
  **Then** an HTTP server starts bound to `127.0.0.1` on the default port, loads the project `Store` once into an `Arc<Store>`, and logs the bound address.

- **Given** a running `serve` instance
  **When** a client requests `GET /`
  **Then** the response is server-rendered HTML listing all documents grouped by type, each row showing id, title, and status.

- **Given** the document list page
  **When** the user applies a status or tag filter
  **Then** htmx updates the list in place to the matching subset without a full page reload.

- **Given** a `serve` instance and a `--port <n>` flag
  **When** the server starts
  **Then** it binds the specified port; absent the flag it binds the default port `8787`.

- **Given** the `web` module source
  **When** the dependency graph is inspected
  **Then** `web` imports only from `engine`, never from `cli` or `tui`.

## Scope

### In Scope

- `web` cargo feature gating the entire `src/web/` module and its async dependencies.
- `lazyspec serve [--port <n>]` subcommand, present only under `--features web`.
- `axum` + `tokio` HTTP server scaffolding (`web::server`, `web::routes`).
- One-time `Store::load` into `Arc<Store>` shared across handlers.
- `GET /` document list grouped by type, with htmx-driven status/tag filters.
- `askama` template scaffolding for the list view.
- Loopback (`127.0.0.1`) bind only; no auth.

### Out of Scope

- Document page, `@ref` expansion, markdown-to-HTML ([[STORY-177|STORY-177-document-page-frontmatter-header-markdown-to-html-ref-expansion]]).
- Search route ([[STORY-178|STORY-178-search-route-over-engine-search]]).
- Graph render and the `flatten_forest`/`compare_siblings` lift ([[STORY-179|STORY-179-lift-flatten-forest-compare-siblings-into-engine-get-graph-tree-render]]).
- GitHub deep-links ([[STORY-180|STORY-180-github-deep-links-repo-coordinates-engine-github-url-per-backend]]).
- OAuth, membership check, sessions, hosted (non-loopback) bind ([[STORY-181|STORY-181-github-oauth-read-gate-membership-check-session-cookies-flip-bind-to-hosted]]).
- The `--bind <addr>` flag: deferred to [[STORY-181|STORY-181-github-oauth-read-gate-membership-check-session-cookies-flip-bind-to-hosted]], where bind policy is tied to auth. This skeleton hardcodes loopback and exposes only `--port`.
- File-watcher reload on `docs/` changes (lands with the first route that benefits; not required for the skeleton).

---

## Relations

**Blocks**

- 🟢 [[STORY-177|STORY-177-document-page-frontmatter-header-markdown-to-html-ref-expansion]] Document page: frontmatter header, markdown-to-HTML, @ref expansion
- 🟢 [[STORY-178|STORY-178-search-route-over-engine-search]] Search route over engine search
- 🟢 [[STORY-179|STORY-179-lift-flatten-forest-compare-siblings-into-engine-get-graph-tree-render]] Lift flatten_forest/compare_siblings into engine; GET /graph tree render
- 🟢 [[STORY-180|STORY-180-github-deep-links-repo-coordinates-engine-github-url-per-backend]] GitHub deep-links: repo coordinates + engine::github_url per backend
- 🟢 [[STORY-181|STORY-181-github-oauth-read-gate-membership-check-session-cookies-flip-bind-to-hosted]] GitHub OAuth read gate, membership check, session cookies; flip bind to hosted

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-239|ITERATION-239-web-serve-skeleton-feature-gate-axum-server-arc-store-get-document-list]] web serve skeleton: feature gate, axum server, Arc<Store>, GET / document list

**Implements**

- ⚫ [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] ~~Read-only web view for lazyspec docs~~

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_239["ITERATION-239 web serve skeleton: feature gate, axum server, Arc<Store>, GET / document list"]
  RFC_052["RFC-052 Read-only web view for lazyspec docs"]
  STORY_176["STORY-176 serve skeleton: feature flag, axum server, Arc<Store>, document list"]
  STORY_177["STORY-177 Document page: frontmatter header, markdown-to-HTML, @ref expansion"]
  STORY_178["STORY-178 Search route over engine search"]
  STORY_179["STORY-179 Lift flatten_forest/compare_siblings into engine; GET /graph tree render"]
  STORY_180["STORY-180 GitHub deep-links: repo coordinates + engine::github_url per backend"]
  STORY_181["STORY-181 GitHub OAuth read gate, membership check, session cookies; flip bind to hosted"]
  STORY_176 -->|implements| RFC_052
  STORY_176 -->|blocks| STORY_177
  STORY_176 -->|blocks| STORY_178
  STORY_176 -->|blocks| STORY_179
  STORY_176 -->|blocks| STORY_180
  STORY_176 -->|blocks| STORY_181
  ITERATION_239 -->|implements| STORY_176
  style STORY_176 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-176-serve-skeleton-feature-flag-axum-server-arc-store-document-list.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/stories/STORY-176-serve-skeleton-feature-flag-axum-server-arc-store-document-list.md) · mirror, do not edit here</sub>
