# ITERATION-009 — Status Command

🟢 `accepted` · [[iteration|Iterations]] · 2026-03-05 · agent · edited 2026-03-27

> **Implements** [[STORY-020|STORY-020-status-command]] Status Command 🟢

## Changes

- Added `src/cli/status.rs` with `run_json` and `run_human`
- Added `Status` subcommand to CLI with `--json` flag
- JSON output: `{ "documents": [...], "validation": { "errors": [], "warnings": [] } }`
- Human-readable output: compact table grouped by type (RFC, STORY, ITERATION, ADR)
- Reuses `doc_to_json` ([[ITERATION-006|ITERATION-006-json-everywhere]]) and `validate_full` ([[ITERATION-008|ITERATION-008-expanded-validation]])

## Test Plan

- `status_json_has_documents_and_validation` — AC1/AC2: JSON has documents array and validation object
- `status_json_includes_all_documents` — AC1: all 3 docs present
- `status_json_documents_use_full_schema` — AC2: full 8-field schema
- `status_human_grouped_by_type` — AC4: grouped table with all types and titles
- `status_empty_project` — AC5: empty arrays in JSON, empty string in human output

## Notes

AC3 (inline validation) is implicitly covered by `status_json_has_documents_and_validation` which checks the validation object is present. All 5 Story ACs covered.

---

## Relations

**Implements**

- 🟢 [[STORY-020|STORY-020-status-command]] Status Command

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_009["ITERATION-009 Status Command"]
  STORY_020["STORY-020 Status Command"]
  ITERATION_009 -->|implements| STORY_020
  style ITERATION_009 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-009-status-command.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/iterations/ITERATION-009-status-command.md) · mirror, do not edit here</sub>
