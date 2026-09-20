# ITERATION-236 — Document page: frontmatter header, markdown-to-HTML, @ref expansion

🟢 `complete` · [[iteration|Iterations]] · 2026-06-30 · unknown · edited 2026-07-01

> **Implements** [[STORY-177|STORY-177-document-page-frontmatter-header-markdown-to-html-ref-expansion]] Document page: frontmatter header, markdown-to-HTML, @ref expansion 🟢

## Objective

Render `GET /doc/{id}`: a structured frontmatter header, the markdown body converted to HTML, and `@ref` directives expanded inline; 404 for unknown ids.

## Context

- Story + ACs: [[STORY-177|STORY-177-document-page-frontmatter-header-markdown-to-html-ref-expansion]] (parent).
- RFC: docs/rfcs/RFC-052-read-only-web-view-for-lazyspec-docs.md (Routes, Layering).
- Conventions: docs/convention/CONVENTION.md, DICTUM-004-testing (test-first), DICTUM-005-tech-stack, DICTUM-003-module-structure. Layering rule: `web` imports only from `engine`, never `cli`/`tui`.
- Skeleton this builds on: [[STORY-176|STORY-176-serve-skeleton-feature-flag-axum-server-arc-store-document-list]] established `web::server`, `web::routes`, the `askama` setup, and the shared `Arc<Store>` under the `web` feature.
- Touch: src/web/routes.rs (add `GET /doc/{id}` handler + register route), src/web/render.rs (markdown-to-HTML helper + frontmatter view model; new if absent), templates for the document page and a not-found page (alongside the [[STORY-176|STORY-176-serve-skeleton-feature-flag-axum-server-arc-store-document-list]] list template), src/web.rs (module wiring if a new submodule is added).
- Engine reuse (do not reimplement): `Store::get` for the `DocMeta` (type, status, author, date, tags, related); `Store::get_body_expanded(path, max_ref_lines, fs)` for `@ref` expansion -- the same path backing `show --expand-references` (see src/cli/show.rs); `Store::parent_of` / `Store::children_of` for relations. Resolve shorthand ids the way src/cli/resolve.rs does.
- Markdown-to-HTML: `pulldown-cmark` is already a dependency but is only wired for terminal rendering today (src/tui/content/gfm). This slice adds the HTML path via `pulldown_cmark::html::push_html` over the expanded body. Expand refs first, then render the result to HTML.

## Satisfies

[[STORY-177|STORY-177-document-page-frontmatter-header-markdown-to-html-ref-expansion]] AC1 (frontmatter header), AC2 (markdown-to-HTML), AC3 (`@ref` expansion), AC4 (404 + not-found page), AC5 (list row links to `/doc/{id}`).

## Tasks

1. Add a frontmatter view model in src/web/render.rs populated from `DocMeta` (type, status, author, date, tags, relations) plus parent/children from the store.
2. Add a markdown-to-HTML helper in src/web/render.rs using `pulldown_cmark::html::push_html`, fed the ref-expanded body from `Store::get_body_expanded`.
3. Add the `askama` document-page template (frontmatter header block above the rendered HTML body) and a not-found template.
4. Test-first: handler tests for the success path (header fields present, body HTML rendered, a `@ref` expanded inline) and the unknown-id path (HTTP 404, rendered not-found page, never 500).
5. Implement the `GET /doc/{id}` handler in src/web/routes.rs: resolve id -> 404 on miss; otherwise render the page. Register the route.
6. Link each row in the [[STORY-176|STORY-176-serve-skeleton-feature-flag-axum-server-arc-store-document-list]] `GET /` list template to `/doc/{id}`.

## Out of scope

- GitHub deep-link on the page -> [[STORY-180|STORY-180-github-deep-links-repo-coordinates-engine-github-url-per-backend]].
- Relationship graph render -> [[STORY-179|STORY-179-lift-flatten-forest-compare-siblings-into-engine-get-graph-tree-render]].
- Search -> [[STORY-178|STORY-178-search-route-over-engine-search]].
- Mermaid/diagram rendering of fenced code blocks (plain markdown-to-HTML only; the static JS widget is a separate follow-up).
- Any write/edit affordance (out of RFC scope).
- Auth / hosted bind -> [[STORY-181|STORY-181-github-oauth-read-gate-membership-check-session-cookies-flip-bind-to-hosted]].

## Verification

- `> [unresolved: path#symbol`] in a body renders as expanded inline content on the page, not the literal `@ref` text.
- `GET /doc/UNKNOWN-999` returns status 404 with the not-found page body, not a 500 or dropped connection.
- A row click on `GET /` lands on the corresponding `/doc/{id}` page.

---

## Relations

**Implements**

- 🟢 [[STORY-177|STORY-177-document-page-frontmatter-header-markdown-to-html-ref-expansion]] Document page: frontmatter header, markdown-to-HTML, @ref expansion

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_236["ITERATION-236 Document page: frontmatter header, markdown-to-HTML, @ref expansion"]
  STORY_177["STORY-177 Document page: frontmatter header, markdown-to-HTML, @ref expansion"]
  ITERATION_236 -->|implements| STORY_177
  style ITERATION_236 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-236-document-page-frontmatter-header-markdown-to-html-ref-expansion.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/iterations/ITERATION-236-document-page-frontmatter-header-markdown-to-html-ref-expansion.md) · mirror, do not edit here</sub>
