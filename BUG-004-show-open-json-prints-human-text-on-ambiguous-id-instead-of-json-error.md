# BUG-004 — show --open --json prints human text on ambiguous ID instead of JSON error

⚪ `fixed` · [[bug|BUGs]] · 2026-07-18 · unknown · edited 2026-07-18

## Summary

`lazyspec show <id> --open --json` on an ambiguous shorthand prints human-readable text to stderr, while plain `show <id> --json` returns the machine-readable `{"error": "ambiguous_id", ...}` shape. Agents driving `--open --json` can't detect ambiguity programmatically.

## Reproduction

1. Two docs whose shorthands collide (e.g. same number across types resolved loosely).
2. `lazyspec show <ambiguous> --json` → JSON error object.
3. `lazyspec show <ambiguous> --open --json` → "Ambiguous ID ... Specify the full path" on stderr, exit 0, no JSON.

## Expected

`--open --json` emits the same `{"error": "ambiguous_id", "ambiguous_matches": [...]}` shape as `run_json`.

## Actual

`run_open` (src/cli/show.rs:214) handles `ResolveError::Ambiguous` with `eprintln!` before the `json` flag is consulted; `run_json` (src/cli/show.rs:182) has the correct JSON branch.

## Fix direction

In `run_open`, when `json` is set, print the same JSON error object as `run_json` and return.

---

## Relations

**Related to**

- 🟢 [[ITERATION-314|ITERATION-314-show-open-json-emits-json-ambiguous-id-error]] show --open --json emits JSON ambiguous_id error

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_004["BUG-004 show --open --json prints human text on ambiguous ID instead of JSON error"]
  ITERATION_314["ITERATION-314 show --open --json emits JSON ambiguous_id error"]
  ITERATION_314 -->|related-to| BUG_004
  style BUG_004 stroke-width:3px
```

</details>

<sub>Source: [docs/bugs/BUG-004-show-open-json-prints-human-text-on-ambiguous-id-instead-of-json-error.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/bugs/BUG-004-show-open-json-prints-human-text-on-ambiguous-id-instead-of-json-error.md) · mirror, do not edit here</sub>
