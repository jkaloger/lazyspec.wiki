# RFC-012 — Architecture Review: YAGNI/DRY Cleanup

🟢 `accepted` · [[rfc|RFCs]] · 2026-03-06 · jkaloger · edited 2026-03-27
[[#refactor|Tag-refactor]] [[#architecture|Tag-architecture]]

> **Related to** [[RFC-009|RFC-009-codebase-quality-baseline]] Codebase Quality Baseline 🟢

## Summary

An audit of the lazyspec codebase against YAGNI and DRY principles surfaced
six findings across the CLI and TUI modules. None are critical, but the
medium-severity items add maintenance cost and increase the chance of
divergent behaviour when one copy gets updated and the other doesn't.

This RFC records the findings and identifies three Stories to address them.

## Context

[[RFC-009|RFC-009-codebase-quality-baseline]] (Codebase Quality Baseline) and [[STORY-028|STORY-028-engine-and-cli-quality]] delivered three cleanup
iterations (engine, CLI/TUI, validation extraction). This RFC continues
that quality trajectory with a narrower lens: eliminating duplication and
removing speculative code.

## Findings

### DRY Violations

#### 1. Frontmatter reconstruction (Medium)

Five call-sites reconstruct a markdown document after modifying its YAML
frontmatter:

| File | Occurrences |
|------|-------------|
| `src/cli/ignore.rs` | 2 (lines 15, 33) |
| `src/cli/link.rs` | 2 (lines 29, 55) |
| `src/tui/app.rs` | 1 (line 21) |

Each uses `format!("---\n{}---\n{}", new_yaml, body)`. The surrounding
read-parse-modify-write logic is also duplicated. A shared
`rewrite_frontmatter` utility would centralise this and prevent subtle
formatting drift (e.g. trailing newlines).

**src/cli/ignore.rs** @ `2c56ed0` (L15)
```rust
    git: &dyn GitRefOps,
```
> [unresolved: src/cli/link.rs#29]
> [unresolved: src/tui/app.rs#21]

#### 2. Document list rendering (Medium)

`draw_doc_list` (ui.rs:156-224) and the list section of `draw_filters_mode`
(ui.rs:736-806) build `ListItem` spans with near-identical logic: status
colour, title truncation, tag display with "N tags" overflow. When one
gets a fix or style change, the other is easy to miss.

> [unresolved: src/tui/ui.rs#draw_doc_list]
> [unresolved: src/tui/ui.rs#draw_filters_mode]

#### 3. Tag rendering loop (Low)

Three locations iterate over tags, call `tag_color()`, and build styled
spans with the same structure (ui.rs lines ~177, ~299, ~759). Could be
a small helper returning `Vec<Span>`.

### YAGNI Violations

#### 4. ViewMode::Metrics placeholder (Medium)

The `Metrics` variant exists in the `ViewMode` enum (app.rs:176), participates
in the mode cycle (app.rs:184-185), and has a render function
`draw_metrics_skeleton` (ui.rs:861) that draws empty blocks with no data.
This is speculative scaffolding with no backing implementation.

> [unresolved: src/tui/app.rs#ViewMode]
> [unresolved: src/tui/ui.rs#draw_metrics_skeleton]

#### 5. Dual JSON output paths in list and search (Low)

`cli/list.rs` and `cli/search.rs` each expose a `pub fn run_json()` alongside
`pub fn run()` which already handles JSON output via a boolean flag. The
`run_json` variants are only called from tests. This isn't dead code, but
it is a redundant API surface. The `run()` functions could be refactored so
tests call the same path the CLI does.

**src/cli/list.rs** @ `2c56ed0` (run_json)
```rust
pub fn run_json(store: &Store, doc_type: Option<&str>, status: Option<&str>) -> String {
    let mut docs = store.list(&build_filter(doc_type, status));
    docs.sort_by(|a, b| DocMeta::sort_by_date(a, b));
    json_output(&docs, store)
}
```
**src/cli/search.rs** @ `2c56ed0` (run_json)
```rust
pub fn run_json(store: &Store, query: &str, doc_type: Option<&str>, fs: &dyn FileSystem) -> String {
    let mut results = store.search(query, fs);
    filter_results(&mut results, doc_type);
    json_output(&results)
}
```

#### 6. resolve_editor_from over-abstraction (Low)

`resolve_editor_from(editor, visual)` (app.rs:26) exists as a parameterised
version of `resolve_editor()` (app.rs:41), but is only called by that wrapper.
The parameterised form is tested directly in `tui_editor_test.rs`, which is
the reason it's public. This is minor, but the indirection adds no value --
the test could call `resolve_editor` with controlled env vars, or the two
functions could be collapsed.

> [unresolved: src/tui/app.rs#resolve_editor_from]

## Stories

### Story 1: Frontmatter Utility Extraction

Extract a shared `rewrite_frontmatter(path, mutate_fn)` utility into the
engine module. Replace all five call-sites. Pure refactor, no behaviour change.

### Story 2: TUI Rendering Consolidation

Extract the document list-item builder into a helper used by both
`draw_doc_list` and `draw_filters_mode`. Consolidate the tag-span rendering
loop into a small function. Pure refactor.

### Story 3: YAGNI Dead Code Removal

- Remove `ViewMode::Metrics` and `draw_metrics_skeleton`
- Collapse `resolve_editor_from` into `resolve_editor` (update tests)
- Unify `run`/`run_json` in list.rs and search.rs into a single code path

## Non-goals

- This RFC does not propose new features or abstractions beyond what's needed
  to eliminate the duplication
- No changes to public CLI behaviour
- No test coverage expansion (though tests will be updated where signatures change)

---

## Relations

**Implemented by** — 0/3 complete

- 🟢 [[STORY-034|STORY-034-frontmatter-utility-extraction]] Frontmatter Utility Extraction
- 🟡 [[STORY-035|STORY-035-tui-rendering-consolidation]] TUI Rendering Consolidation
- 🟢 [[STORY-036|STORY-036-yagni-dead-code-removal]] YAGNI Dead Code Removal

**Related to**

- 🟢 [[AUDIT-001|AUDIT-001-architecture-documentation-review]] Architecture Documentation Review
- 🟢 [[RFC-009|RFC-009-codebase-quality-baseline]] Codebase Quality Baseline
- 🟢 [[RFC-032|RFC-032-code-quality-remediation-audit-007-findings]] Code Quality Remediation: AUDIT-007 Findings

<details><summary>Graph</summary>

```mermaid
graph LR
  AUDIT_001["AUDIT-001 Architecture Documentation Review"]
  RFC_009["RFC-009 Codebase Quality Baseline"]
  RFC_012["RFC-012 Architecture Review: YAGNI/DRY Cleanup"]
  RFC_032["RFC-032 Code Quality Remediation: AUDIT-007 Findings"]
  STORY_034["STORY-034 Frontmatter Utility Extraction"]
  STORY_035["STORY-035 TUI Rendering Consolidation"]
  STORY_036["STORY-036 YAGNI Dead Code Removal"]
  RFC_012 -->|related-to| RFC_009
  AUDIT_001 -->|related-to| RFC_012
  RFC_032 -->|related-to| RFC_012
  STORY_034 -->|implements| RFC_012
  STORY_035 -->|implements| RFC_012
  STORY_036 -->|implements| RFC_012
  style RFC_012 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-012-architecture-review-yagni-dry-cleanup.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/rfcs/RFC-012-architecture-review-yagni-dry-cleanup.md) · mirror, do not edit here</sub>
