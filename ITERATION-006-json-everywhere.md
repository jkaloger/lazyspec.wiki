# ITERATION-006 — JSON Everywhere

🟢 `accepted` · [[iteration|Iterations]] · 2026-03-05 · agent · edited 2026-03-27

> **Implements** [[STORY-021|STORY-021-json-everywhere]] JSON Everywhere 🟢

## Changes

- Added `src/cli/json.rs` with `doc_to_json()` helper producing consistent schema: path, title, type, status, author, date, tags, related
- Added `--json` flag to `show` command (`run_json`) — includes body field
- Added `--json` flag to `create` command (`run_json`) — parses created file back into schema
- Updated `list --json` to use full schema (was only path, title, type, status)
- Updated `search --json` to use full schema plus match_field and snippet
- AC4 (context --json) deferred to [[STORY-019|STORY-019-context-command]] iteration since `context` command doesn't exist yet

## Test Plan

- `doc_to_json_includes_full_schema` — all 8 schema fields present
- `doc_to_json_includes_related` — related array with type and target
- `show_json_includes_body` — body field present in show output
- `show_json_output` — full show --json round-trip with all fields
- `create_json_output` — create --json returns created doc schema
- `list_json_includes_full_schema` — list --json now includes author, date, tags, related
- `search_json_includes_full_schema` — search --json includes full schema plus match_field/snippet

## Notes

Type field uses lowercase in JSON (`rfc`, `story`, `iteration`, `adr`) matching the YAML frontmatter format, not the Display impl's uppercase format.

---

## Relations

**Implements**

- 🟢 [[STORY-021|STORY-021-json-everywhere]] JSON Everywhere

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_006["ITERATION-006 JSON Everywhere"]
  STORY_021["STORY-021 JSON Everywhere"]
  ITERATION_006 -->|implements| STORY_021
  style ITERATION_006 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-006-json-everywhere.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/iterations/ITERATION-006-json-everywhere.md) · mirror, do not edit here</sub>
