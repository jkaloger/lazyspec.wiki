# BUG-006 — Push-failure warnings stderr-only; --json mutation output lacks unsynced signal

⚪ `triaged` · [[bug|BUGs]] · 2026-07-18 · unknown · edited 2026-07-18

## Summary

When a git-ref store mutation saves locally but fails to push, the warning goes to stderr only. `--json` stdout output for the mutation carries no field indicating the doc is unsynced — agents consuming JSON see a clean success.

## Reproduction

1. git-ref-backed type with unreachable remote.
2. `lazyspec create <type> "x" --json` (or update/advance).
3. stderr: "warning: DOC-123 was saved locally but could not be pushed...". stdout JSON: normal success, no sync field.

## Expected

JSON mutation output signals local-only state, e.g. `"synced": false` or a `"warnings": [...]` array.

## Actual

`push_failure_warning` (src/engine/git_ref_store.rs:47) emitted via `eprintln!` at src/engine/git_ref_store.rs:140 and :324; nothing reaches the CLI layer's JSON serialization.

## Fix direction

Surface push outcome from the store to the CLI (return value, not stderr), and include it in every mutation's JSON output. Applies to create/update/advance/link across stores that push.

---

## Relations

**Related to**

- 🟢 [[ITERATION-316|ITERATION-316-surface-push-failure-outcome-in-mutation-json-output]] Surface push-failure outcome in mutation JSON output

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_006["BUG-006 Push-failure warnings stderr-only; --json mutation output lacks unsynced signal"]
  ITERATION_316["ITERATION-316 Surface push-failure outcome in mutation JSON output"]
  ITERATION_316 -->|related-to| BUG_006
  style BUG_006 stroke-width:3px
```

</details>

<sub>Source: [docs/bugs/BUG-006-push-failure-warnings-stderr-only-json-mutation-output-lacks-unsynced-signal.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/bugs/BUG-006-push-failure-warnings-stderr-only-json-mutation-output-lacks-unsynced-signal.md) · mirror, do not edit here</sub>
