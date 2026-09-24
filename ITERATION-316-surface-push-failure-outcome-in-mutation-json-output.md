# ITERATION-316 — Surface push-failure outcome in mutation JSON output

🟢 `complete` · [[iteration|Iterations]] · 2026-07-18 · unknown · edited 2026-07-18

> **Implements** [[STORY-211|STORY-211-machine-readable-output-for-all-mutating-commands]] Machine-readable output for all mutating commands 🟢
>
> **Related to** [[BUG-006|BUG-006-push-failure-warnings-stderr-only-json-mutation-output-lacks-unsynced-signal]] Push-failure warnings stderr-only; --json mutation output lacks unsynced signal ⚪

## Objective

git-ref store push outcome returned from store to CLI + surfaced in every mutation JSON (`synced: false` / `warnings: [...]`), not stderr-only. Fixes [[BUG-006|BUG-006-push-failure-warnings-stderr-only-json-mutation-output-lacks-unsynced-signal]].

## Satisfies

[[BUG-006|BUG-006-push-failure-warnings-stderr-only-json-mutation-output-lacks-unsynced-signal]] (defect under [[STORY-211|STORY-211-machine-readable-output-for-all-mutating-commands]] machine-readable mutation output).

## Context

- Layers: engine (src/engine/git_ref_store.rs) returns outcome; CLI (src/cli) serializes it. TUI unaffected but must still compile against changed store signatures.
- Bug: `push_failure_warning` (src/engine/git_ref_store.rs:47) emitted via `eprintln!` at src/engine/git_ref_store.rs:140 and :324 → nothing reaches CLI JSON. `--json` mutation stdout shows clean success while doc saved local-only.
- Applies to create/update/link (and advance) on pushing stores. Non-pushing stores → no warning / `synced: true` default.

## Tasks

1. Engine: change pushing mutation ops to RETURN push outcome (e.g. enum synced vs local-only-with-warning) instead of `eprintln!` at git_ref_store.rs:140 + :324. Keep `push_failure_warning` text as the warning payload.
2. Thread outcome up through store mutation return types to CLI create/update/link/advance handlers.
3. CLI: include in every mutation `--json` output — `"synced": false` plus `"warnings": [<push_failure_warning text>]` on failure; `"synced": true` / omitted warnings on success. Keep human (non-json) stderr warning behaviour.
4. Tests: unit — pushing store w/ unreachable remote → mutation returns local-only outcome; CLI JSON contains `synced:false` + warnings. Success path → `synced:true`, no warnings. Non-pushing store unaffected.

## Out of scope

- Retry/auto-repush logic.
- Changing warning wording.
- Non-mutating commands.

## Principles/conventions

- CLAUDE.md: engine has no I/O assumptions — return outcome, do not print from engine. CLI owns serialization. Update TUI call sites to compile; mirror any user-facing signal.

## Verification

git-ref type + unreachable remote: `create <type> x --json` stdout has `"synced": false`. `cargo test`.

---

## Relations

**Implements**

- 🟢 [[STORY-211|STORY-211-machine-readable-output-for-all-mutating-commands]] Machine-readable output for all mutating commands

**Related to**

- ⚪ [[BUG-006|BUG-006-push-failure-warnings-stderr-only-json-mutation-output-lacks-unsynced-signal]] Push-failure warnings stderr-only; --json mutation output lacks unsynced signal

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_006["BUG-006 Push-failure warnings stderr-only; --json mutation output lacks unsynced signal"]
  ITERATION_316["ITERATION-316 Surface push-failure outcome in mutation JSON output"]
  STORY_211["STORY-211 Machine-readable output for all mutating commands"]
  ITERATION_316 -->|implements| STORY_211
  ITERATION_316 -->|related-to| BUG_006
  style ITERATION_316 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-316-surface-push-failure-outcome-in-mutation-json-output.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/iterations/ITERATION-316-surface-push-failure-outcome-in-mutation-json-output.md) · mirror, do not edit here</sub>
