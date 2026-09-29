# ITERATION-320 — Assignee core field: engine, stores, update flag, JSON

🟢 `complete` · [[iteration|Iterations]] · 2026-07-18 · unknown · edited 2026-07-18

> **Implements** [[STORY-222|STORY-222-assignee-as-first-class-frontmatter]] Assignee as first-class frontmatter 🟢
>
> **Blocks** [[ITERATION-321|ITERATION-321-assignee-remote-inheritance-and-write-through-github-clickup]] Assignee remote inheritance and write-through (github, clickup) 🟢
>
> **Blocks** [[ITERATION-322|ITERATION-322-assignee-display-surfaces-tui-web-cli]] Assignee display surfaces: TUI, web, CLI 🟢

## Objective

`assignee` first-class frontmatter field on `DocMeta`. Parse/serialize all local stores (filesystem, git-ref, cache). Settable via `update <id> --assignee <name>`. Surface in `show --json` + `status --json`. Optional, absent-from-frontmatter when unset.

## Satisfies

[[STORY-222|STORY-222-assignee-as-first-class-frontmatter]] AC1, AC2, AC6. AC3/AC4/AC5 deferred — see Out of scope.

## Context

- Story + ACs: [[STORY-222|STORY-222-assignee-as-first-class-frontmatter]].
- First-class, NOT custom attribute. [[STORY-150|STORY-150-custom-frontmatter-attribute-schema-capture-and-validation]] / [[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] `--attr` is dynamic `attributes: BTreeMap` map. Assignee deliberately first-class: hardcoded field on `DocMeta` + every backend serializer, mirroring `tags`/`status`.
- Field type: `pub assignee: Option<String>` (single). Multi-assignee out of scope. AC6 absent-when-unset => `#[serde(default, skip_serializing_if = "Option::is_none")]` on serialize structs. NOTE divergence: `tags` emits `tags: []` always (no skip); assignee MUST skip when `None`.
- Touch engine: `src/engine/document.rs` — `DocMeta` (~L318), `RawFrontmatter` (~L339, `#[serde(default)]`), `parse_with_schema` (~L468), struct-literal sites (L497-513, ~L864). `src/engine/store_dispatch.rs` — `CacheFrontmatter` (L20-36, `skip_serializing_if`), `render_cache_content` (~L2205). `src/engine/fs_ops.rs` — `RESERVED_UPDATE_KEYS` (L289), `default_template` (L44). `src/engine/git_ref_store.rs` — `build_markdown` template (L120), `update` generic key/value path (L370).
- Touch CLI: `src/cli/update.rs` — add `--assignee <NAME>` flag pushing `("assignee", val)` into `updates` slice. `ops::update::run_with_config` is key-agnostic `&[(&str,&str)]` dispatch — NO `src/engine/ops/update.rs` change (no lifecycle gate for assignee). `src/cli/json.rs` — `doc_to_json` (L19-45) add `"assignee"` key (feeds show + status via `doc_to_json_with_family`).

## Tasks

1. Test-first (engine, `document.rs` tests): parse `assignee: alice` => `DocMeta.assignee == Some("alice")`; parse without key => `None` (AC6); serialize `None` => no `assignee:` line (AC6); round-trip preserve.
2. `document.rs`: add `pub assignee: Option<String>` to `DocMeta` (~L318) + `RawFrontmatter` (~L339, `#[serde(default)]`); assign in `parse_with_schema` (~L468); fix struct-literal sites (L497-513, ~L864).
3. Filesystem (`fs_ops.rs`): add `"assignee"` to `RESERVED_UPDATE_KEYS` (L289) for in-place line replace/insert; do NOT seed `assignee:` in `default_template` (L44) — absent-when-unset. Empty value clears line.
4. git-ref (`git_ref_store.rs`): `build_markdown` template (L120) omit `assignee` when `None`; verify generic `update` path (L370) sets scalar and empty string clears.
5. Cache (`store_dispatch.rs`): add `assignee` to `CacheFrontmatter` (L20-36) with `skip_serializing_if = "Option::is_none"`; populate in `render_cache_content` (~L2205) — else field dropped on materialized-backend cache write.
6. CLI (`update.rs`): `--assignee <NAME>` flag => `("assignee", value)` tuple into `updates`. Empty string clears.
7. CLI json (`json.rs`): `doc_to_json` (L19-45) add `"assignee"` (null when `None`).
8. Test-first (CLI integration): `update X --assignee alice` then `show X --json` and `status --json` show assignee; unset doc => null/absent.
9. Update README `update` command section: document `--assignee` flag + `assignee` in `show`/`status` JSON.

## Out of scope

- AC3/AC4 github-issues + clickup inherit-on-sync + write-through → next slice (blocks this).
- AC5 TUI / web / CLI display (list column + detail view) → surfaces slice.
- Assignee filtering (`store.rs` `Filter` L20-25) — [[STORY-222|STORY-222-assignee-as-first-class-frontmatter]] out-of-scope.
- Multi-assignee — single `Option<String>` only.

## Principles / conventions

- CLAUDE.md: run dev via `cargo run`, `--json` machine output, update README on CLI change, account for engine change across tui/web/cli.
- Mirror existing first-class `tags`/`status` handling; do NOT model as `--attr` custom attribute.

## Verification

- Doc with no assignee: frontmatter has NO `assignee:` line (AC6); `show --json` assignee null.
- `update X --assignee bob`: file frontmatter gains `assignee: bob`; `show`/`status --json` reflect (AC1, AC2).
- git-ref-backed doc: settable via `update` only, no hand-edit (AC2).

---

## Relations

**Blocks**

- 🟢 [[ITERATION-321|ITERATION-321-assignee-remote-inheritance-and-write-through-github-clickup]] Assignee remote inheritance and write-through (github, clickup)
- 🟢 [[ITERATION-322|ITERATION-322-assignee-display-surfaces-tui-web-cli]] Assignee display surfaces: TUI, web, CLI

**Implements**

- 🟢 [[STORY-222|STORY-222-assignee-as-first-class-frontmatter]] Assignee as first-class frontmatter

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_320["ITERATION-320 Assignee core field: engine, stores, update flag, JSON"]
  ITERATION_321["ITERATION-321 Assignee remote inheritance and write-through (github, clickup)"]
  ITERATION_322["ITERATION-322 Assignee display surfaces: TUI, web, CLI"]
  STORY_222["STORY-222 Assignee as first-class frontmatter"]
  ITERATION_320 -->|implements| STORY_222
  ITERATION_320 -->|blocks| ITERATION_321
  ITERATION_320 -->|blocks| ITERATION_322
  style ITERATION_320 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-320-assignee-core-field-engine-stores-update-flag-json.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/iterations/ITERATION-320-assignee-core-field-engine-stores-update-flag-json.md) · mirror, do not edit here</sub>
