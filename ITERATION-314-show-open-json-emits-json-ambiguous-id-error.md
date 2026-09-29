# ITERATION-314 — show --open --json emits JSON ambiguous_id error

🟢 `complete` · [[iteration|Iterations]] · 2026-07-18 · unknown · edited 2026-07-18

> **Implements** [[STORY-219|STORY-219-open-documents-in-external-viewers]] Open documents in external viewers 🟢
>
> **Related to** [[BUG-004|BUG-004-show-open-json-prints-human-text-on-ambiguous-id-instead-of-json-error]] show --open --json prints human text on ambiguous ID instead of JSON error ⚪

## Objective

`show <id> --open --json` on ambiguous shorthand emits same JSON error object as plain `show --json`, not human stderr. Fixes [[BUG-004|BUG-004-show-open-json-prints-human-text-on-ambiguous-id-instead-of-json-error]].

## Satisfies

[[BUG-004|BUG-004-show-open-json-prints-human-text-on-ambiguous-id-instead-of-json-error]] (defect under [[STORY-219|STORY-219-open-documents-in-external-viewers]], AC2 CLI parity path).

## Context

- Layer: CLI only (src/cli).
- Bug: `run_open` (src/cli/show.rs:214) handles `ResolveError::Ambiguous` via `eprintln!` BEFORE consulting `json` flag → exit 0, no JSON. `run_json` (src/cli/show.rs:182) has correct branch emitting `{"error":"ambiguous_id","ambiguous_matches":[...]}`.
- Target shape (copy exactly from run_json:182): `{"error":"ambiguous_id","ambiguous_matches":[...]}`.

## Tasks

1. Test-first: CLI test — ambiguous shorthand + `--open --json` → stdout parses as `{"error":"ambiguous_id","ambiguous_matches":[...]}`, matches run_json output; no human stderr text.
2. In `run_open` (show.rs:214): when `json` set + `ResolveError::Ambiguous`, print same JSON error object as run_json:182 and return (factor shared emit helper if trivial).
3. Preserve non-json `--open` human stderr behaviour unchanged.

## Out of scope

- [[BUG-005|BUG-005-cli-show-open-does-not-whitespace-split-viewer-command]] viewer whitespace-split (sibling iteration).
- Other ResolveError variants beyond Ambiguous (unless run_json diverges — match it).

## Principles/conventions

- CLAUDE.md: machine-readable JSON for agent-driven commands. CLI depends on engine, never TUI.

## Verification

Two colliding shorthands; `show <ambig> --open --json` stdout == `show <ambig> --json` stdout. `cargo test`.

---

## Relations

**Implements**

- 🟢 [[STORY-219|STORY-219-open-documents-in-external-viewers]] Open documents in external viewers

**Related to**

- ⚪ [[BUG-004|BUG-004-show-open-json-prints-human-text-on-ambiguous-id-instead-of-json-error]] show --open --json prints human text on ambiguous ID instead of JSON error

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_004["BUG-004 show --open --json prints human text on ambiguous ID instead of JSON error"]
  ITERATION_314["ITERATION-314 show --open --json emits JSON ambiguous_id error"]
  STORY_219["STORY-219 Open documents in external viewers"]
  ITERATION_314 -->|implements| STORY_219
  ITERATION_314 -->|related-to| BUG_004
  style ITERATION_314 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-314-show-open-json-emits-json-ambiguous-id-error.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/iterations/ITERATION-314-show-open-json-emits-json-ambiguous-id-error.md) · mirror, do not edit here</sub>
