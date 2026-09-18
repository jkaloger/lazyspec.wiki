# STORY-127 — init writes relationships and rules

🟢 `accepted` · [[story|Stories]] · 2026-06-18 · jkaloger · edited 2026-06-18

> **Implements** [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] Unopinionated document types and relationships 🟢

## Context

[[ADR-011|ADR-011-strict-config-load-with-no-engine-baked-defaults]] strips the engine of all built-in defaults: relationship vocabulary and validation rules no longer exist in code, so a loaded project must declare them in `.lazyspec.toml` or it won't load. That makes `init` the sole source of the starter set. Today `init` already writes the `[[types]]` block; it must now also emit the 4 historical relationships and the 3 historical rules so a fresh checkout loads and behaves identically to the pre-refactor builtins.

## Acceptance Criteria

- **Given** an empty directory with no `.lazyspec.toml`
  **When** `lazyspec init` runs
  **Then** the generated `.lazyspec.toml` contains a `[[relationships]]` block declaring the 4 historical relationships: `implements` (inverse `implemented-by`), `supersedes` (inverse `superseded-by`), `blocks` (inverse `blocked-by`), and `related-to`.

- **Given** the same `init` run
  **When** the `related-to` relationship is examined
  **Then** it is written as symmetric with no `inverse` field.

- **Given** an empty directory with no `.lazyspec.toml`
  **When** `lazyspec init` runs
  **Then** the generated `.lazyspec.toml` contains the 3 historical `[[rules]]`: `stories-need-rfcs` (parent-child story→rfc, link `implements`, severity warning), `iterations-need-stories` (parent-child iteration→story, link `implements`, severity error), and `adrs-need-relations` (relation-existence on adr, require `any-relation`, severity error).

- **Given** a project freshly created by `init`
  **When** any command that loads the config runs against it
  **Then** the config loads with no strict-load error, and validation produces the same results as the pre-refactor engine builtins.

- **Given** a directory where `.lazyspec.toml` already exists
  **When** `lazyspec init` runs
  **Then** it refuses with the existing "already exists" error and writes nothing (unchanged behavior; migrating existing configs is out of scope).

## Scope

### In Scope

- `lazyspec init`'s scaffold output emits a `[[relationships]]` block with the 4 historical relationships and their inverses (`related-to` symmetric, no inverse), alongside the `[[types]]` it already writes.
- `lazyspec init`'s scaffold output emits a `[[rules]]` block with the 3 historical rules.
- A freshly `init`-ed project loads cleanly under strict load and validates identically to the pre-refactor builtins.

### Out of Scope

- Migrating existing `.lazyspec.toml` files via `fix` ([[STORY-128|STORY-128-fix-config-migration]]).
- The relationship registry / newtype machinery ([[STORY-126|STORY-126-relationship-vocabulary-as-config]]).
- Removing the defaults from the engine ([[STORY-125|STORY-125-strict-config-driven-document-types]]).

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-179|ITERATION-179-init-writes-relationships-and-rules]] Init writes relationships and rules

**Implements**

- 🟢 [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] Unopinionated document types and relationships

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_179["ITERATION-179 Init writes relationships and rules"]
  RFC_042["RFC-042 Unopinionated document types and relationships"]
  STORY_127["STORY-127 init writes relationships and rules"]
  STORY_127 -->|implements| RFC_042
  ITERATION_179 -->|implements| STORY_127
  style STORY_127 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-127-init-writes-relationships-and-rules.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-127-init-writes-relationships-and-rules.md) · mirror, do not edit here</sub>
