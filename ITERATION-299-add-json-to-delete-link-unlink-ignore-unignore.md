# ITERATION-299 — Add --json to delete, link, unlink, ignore, unignore

🟢 `complete` · [[iteration|Iterations]] · 2026-07-16 · agent · edited 2026-07-16

> **Implements** [[STORY-211|STORY-211-machine-readable-output-for-all-mutating-commands]] Machine-readable output for all mutating commands 🟢
>
> **Blocks** [[ITERATION-300|ITERATION-300-hoist-doc-ops-into-engine-ops-layer-and-dedupe-store-wiring]] Hoist doc ops into engine ops layer and dedupe store wiring 🟢

## Objective

`--json` on delete, link, unlink, ignore, unignore.

## Satisfies

[[STORY-211|STORY-211-machine-readable-output-for-all-mutating-commands]] AC1, AC2, AC3.

## Context

- Finding: [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] F4. Pattern to mirror: `tag` command (`src/main.rs:310-331`, `src/cli/tag.rs`).
- Touch: `src/cli.rs:151-180,223-234` (clap defs), `src/main.rs:267-297,352-363` (dispatch printlns), respective `src/cli/*.rs` runners (`LinkOutcome` etc. already structured)
- Convention: CONVENTION principle 2; [[DICTUM-006|DICTUM-006-cli-patterns]] (CLI patterns)

## Tasks

1. Add `--json` flag to 5 clap variants.
2. Serialize existing outcomes (id, path, action, target) per command; human output unchanged sans flag.
3. Integration tests: each command × `--json` → valid JSON w/ expected fields.
4. README flag mentions where commands documented.
5. `cargo test`.

## Out of scope

`setup`, `skills` ([[STORY-211|STORY-211-machine-readable-output-for-all-mutating-commands]] out-of-scope). Changing outcome semantics.

## Verification

`for c in delete link unlink ignore unignore; do lazyspec $c --help | grep -q json; done` all pass; outputs parse w/ jq.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-298|ITERATION-298-mutation-correctness-fixes-link-panic-git-ref-update-shorthand-ambiguity-create-json-id]] Mutation correctness fixes: link panic, git-ref update, shorthand ambiguity, create json id

**Blocks**

- 🟢 [[ITERATION-300|ITERATION-300-hoist-doc-ops-into-engine-ops-layer-and-dedupe-store-wiring]] Hoist doc ops into engine ops layer and dedupe store wiring

**Implements**

- 🟢 [[STORY-211|STORY-211-machine-readable-output-for-all-mutating-commands]] Machine-readable output for all mutating commands

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_298["ITERATION-298 Mutation correctness fixes: link panic, git-ref update, shorthand ambiguity, create json id"]
  ITERATION_299["ITERATION-299 Add --json to delete, link, unlink, ignore, unignore"]
  ITERATION_300["ITERATION-300 Hoist doc ops into engine ops layer and dedupe store wiring"]
  STORY_211["STORY-211 Machine-readable output for all mutating commands"]
  ITERATION_299 -->|implements| STORY_211
  ITERATION_299 -->|blocks| ITERATION_300
  ITERATION_298 -->|blocks| ITERATION_299
  style ITERATION_299 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-299-add-json-to-delete-link-unlink-ignore-unignore.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/iterations/ITERATION-299-add-json-to-delete-link-unlink-ignore-unignore.md) · mirror, do not edit here</sub>
