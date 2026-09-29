# STORY-128 — fix --config migration

🟢 `accepted` · [[story|Stories]] · 2026-06-18 · jkaloger · edited 2026-06-18

> **Implements** [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] Unopinionated document types and relationships 🟢

## Context

Strict load ([[RFC-042|RFC-042-unopinionated-document-types-and-relationships]]) makes a missing `[[relationships]]` or `[[rules]]` block a hard error, which breaks every existing project on upgrade since the four historical relationships and three historical rules were previously implicit. `init` only scaffolds fresh projects and refuses when `.lazyspec.toml` exists, so it cannot repair an upgraded project. Per [[ADR-012|ADR-012-config-migration-via-fix-config-with-lenient-read]], `fix` is the migration path: it already tolerates broken document frontmatter that normal load rejects, so it is extended one layer up to repair config. Because strict load would reject the very config `fix` must read, this requires a lenient config read that bypasses strict load — the chicken-and-egg that the lenient path resolves.

## Acceptance Criteria

- **Given** an existing `.lazyspec.toml` with `[[types]]` but no `[[relationships]]` or `[[rules]]`
  **When** the user runs `lazyspec fix --config`
  **Then** the four standard relationships (implements/implemented-by, supersedes/superseded-by, blocks/blocked-by, related-to symmetric) and the three standard rules (stories-need-rfcs warning, iterations-need-stories error, adrs-need-relations error) are injected into the file.

- **Given** the same config missing the standard blocks
  **When** the user runs `lazyspec fix --config --dry-run`
  **Then** the additions that would be made are reported and `.lazyspec.toml` is left unchanged on disk.

- **Given** a config that has been repaired by `fix --config`
  **When** any command loads the project under strict load
  **Then** the project loads with no strict-load error and existing relationship references validate against the injected set.

- **Given** documents with incomplete frontmatter alongside the config
  **When** the user runs `lazyspec fix --config`
  **Then** only `.lazyspec.toml` is modified and no document files are touched (config-only scope).

- **Given** a config still missing `[[relationships]]`
  **When** any command hits strict load and fails
  **Then** the emitted error names `lazyspec fix` as the remedy.

- **Given** a config already containing the standard blocks
  **When** the user runs `lazyspec fix --config` a second time
  **Then** no blocks are duplicated and the file is left unchanged (idempotent).

## Scope

### In Scope

- A `--config` flag on `fix` that scopes the run to config-only and skips all document fixes.
- A lenient config read path that bypasses strict load so `fix` can operate on a `.lazyspec.toml` missing `[[relationships]]`/`[[rules]]`.
- Injecting the missing standard relationship and rule blocks into an existing `.lazyspec.toml`.
- `--dry-run` previewing the additions without writing the file.
- Idempotent behaviour: running `fix --config` on an already-migrated config makes no changes.
- The strict-load error message naming `lazyspec fix` as the remedy.

### Out of Scope

- The fresh-project `init` scaffold writing the blocks for new projects ([[STORY-127|STORY-127-init-writes-relationships-and-rules]]).
- The relationship model and registry ([[STORY-126|STORY-126-relationship-vocabulary-as-config]]).
- Removing the doc-type defaults from the engine ([[STORY-125|STORY-125-strict-config-driven-document-types]]).

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-178|ITERATION-178-fix-config-migration]] Fix --config migration

**Implements**

- 🟢 [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] Unopinionated document types and relationships

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_178["ITERATION-178 Fix --config migration"]
  RFC_042["RFC-042 Unopinionated document types and relationships"]
  STORY_128["STORY-128 fix --config migration"]
  STORY_128 -->|implements| RFC_042
  ITERATION_178 -->|implements| STORY_128
  style STORY_128 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-128-fix-config-migration.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/stories/STORY-128-fix-config-migration.md) · mirror, do not edit here</sub>
