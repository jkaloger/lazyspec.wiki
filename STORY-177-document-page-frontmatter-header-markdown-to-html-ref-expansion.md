# STORY-177 — Document page: frontmatter header, markdown-to-HTML, @ref expansion

🟢 `complete` · [[story|Stories]] · 2026-06-30 · jkaloger · edited 2026-07-01

> **Implements** [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] ~~Read-only web view for lazyspec docs~~ ⚫

## Context

[[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] specifies a per-document web page. This story renders `GET /doc/{id}`: a structured frontmatter header, the markdown body rendered to HTML, and `@ref` directives expanded inline. It reuses the engine wholesale -- `pulldown-cmark` (already a dependency) for markdown-to-HTML, and the existing expand-references logic that backs `show --expand-references`. No new domain logic; the web layer only renders what the engine already produces. Depends on [[STORY-176|STORY-176-serve-skeleton-feature-flag-axum-server-arc-store-document-list]] (the `serve` skeleton and `Arc<Store>`).

## Acceptance Criteria

- **Given** a running `serve` instance and a valid document id
  **When** a client requests `GET /doc/{id}`
  **Then** the response renders the document's frontmatter (type, status, author, date, tags, relations) as a structured header above the body.

- **Given** a document whose body contains markdown
  **When** the document page renders
  **Then** the body is converted to HTML via the engine's `pulldown-cmark` pipeline.

- **Given** a document body containing `@ref` directives
  **When** the page renders
  **Then** each `@ref` is expanded inline using the same engine logic that backs `show --expand-references`.

- **Given** an unknown document id
  **When** a client requests `GET /doc/{id}`
  **Then** the server responds with HTTP 404 and a rendered not-found page (a handled response, never a 500 or a dropped connection).

- **Given** the document list from [[STORY-176|STORY-176-serve-skeleton-feature-flag-axum-server-arc-store-document-list]]
  **When** the user clicks a document row
  **Then** they navigate to that document's `/doc/{id}` page.

## Scope

### In Scope

- `GET /doc/{id}` route and `askama` template.
- Frontmatter header rendering from the engine document model.
- Markdown-to-HTML via the engine's existing `pulldown-cmark` usage.
- `@ref` expansion reusing the engine's expand-references logic.
- 404 handling for unknown ids.

### Out of Scope

- GitHub deep-link on the page ([[STORY-180|STORY-180-github-deep-links-repo-coordinates-engine-github-url-per-backend]]).
- Relationship graph render ([[STORY-179|STORY-179-lift-flatten-forest-compare-siblings-into-engine-get-graph-tree-render]]).
- Search ([[STORY-178|STORY-178-search-route-over-engine-search]]).
- Any write/edit affordance (out of RFC scope entirely).
- Mermaid/diagram rendering of fenced code blocks. The page renders plain markdown to HTML; the static JS diagram widget is a separate follow-up and no AC here depends on it.

---

## Relations

**Blocked by**

- 🟢 [[STORY-176|STORY-176-serve-skeleton-feature-flag-axum-server-arc-store-document-list]] serve skeleton: feature flag, axum server, Arc<Store>, document list

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-236|ITERATION-236-document-page-frontmatter-header-markdown-to-html-ref-expansion]] Document page: frontmatter header, markdown-to-HTML, @ref expansion

**Implements**

- ⚫ [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] ~~Read-only web view for lazyspec docs~~

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_236["ITERATION-236 Document page: frontmatter header, markdown-to-HTML, @ref expansion"]
  RFC_052["RFC-052 Read-only web view for lazyspec docs"]
  STORY_176["STORY-176 serve skeleton: feature flag, axum server, Arc<Store>, document list"]
  STORY_177["STORY-177 Document page: frontmatter header, markdown-to-HTML, @ref expansion"]
  STORY_177 -->|implements| RFC_052
  ITERATION_236 -->|implements| STORY_177
  STORY_176 -->|blocks| STORY_177
  style STORY_177 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-177-document-page-frontmatter-header-markdown-to-html-ref-expansion.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/stories/STORY-177-document-page-frontmatter-header-markdown-to-html-ref-expansion.md) · mirror, do not edit here</sub>
