# STORY-205 — Emit JSON Schema for .lazyspec.toml via config schema command

🟢 `complete` · [[story|Stories]] · 2026-07-10 · jkaloger · edited 2026-07-16

> **Implements** [[RFC-058|RFC-058-toml-config-schema-for-llm-reference-and-lsp-autocomplete]] TOML config schema for LLM reference and LSP autocomplete 🟢

## Story

As a developer or agent editing `.lazyspec.toml`, I want `lazyspec config schema` to emit an authoritative JSON Schema of the config format, so I can write valid config with editor autocomplete and machine-readable reference instead of inferring from README prose.

Walking skeleton for [[RFC-058|RFC-058-toml-config-schema-for-llm-reference-and-lsp-autocomplete]]: command + derived schema + field descriptions. Publishing (CI release asset, `#:schema` header in `init`) is a follow-up slice.

## Acceptance Criteria

1. **Emit anywhere.** Given any directory (lazyspec project or not), when `lazyspec config schema` runs, then stdout is one valid JSON Schema document, exit 0. `--json` accepted; output identical.
2. **Faithful to parse path.** Schema derives from `RawConfig` and nested types (the structs `Config::parse_inner` deserializes) — not from `Config`. Given this repo's own `.lazyspec.toml` converted to JSON, when validated against the emitted schema, then it passes.
3. **Serde fidelity.** Given TOML with `severity = "fatal"` (invalid enum value), when validated against the schema, then validation fails. Rule variants keyed by `shape` tag; store backends use kebab-case names (`github-issues`, `clickup-tasks`); lowercase enum renames honored.
4. **Descriptions present.** Every top-level config section and every `[[types]]` field carries a non-empty `description` sourced from Rust doc comments.
5. **Layering.** Schema generation lives in engine (`config_schema()` returning `schemars::Schema`); CLI only serializes. `RawConfig` stays private.
6. **README documents the command** in the config inspection section.

## Non-Goals

- Publishing schema per release; `lazyspec init` writing `#:schema` header (follow-up story)
- SchemaStore submission
- Runtime validation of config against the schema — `parse_inner`'s hand-written validation stays authoritative

---

## Relations

**Implemented by** — 2/2 complete

- 🟢 [[ITERATION-289|ITERATION-289-clickup-task-type-config-plumbing-and-validation]] clickup_task_type config plumbing and validation
- 🟢 [[ITERATION-290|ITERATION-290-clickup-tasks-read-filter-and-create-stamping]] clickup-tasks read filter and create stamping

**Implements**

- 🟢 [[RFC-058|RFC-058-toml-config-schema-for-llm-reference-and-lsp-autocomplete]] TOML config schema for LLM reference and LSP autocomplete

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_289["ITERATION-289 clickup_task_type config plumbing and validation"]
  ITERATION_290["ITERATION-290 clickup-tasks read filter and create stamping"]
  RFC_058["RFC-058 TOML config schema for LLM reference and LSP autocomplete"]
  STORY_205["STORY-205 Emit JSON Schema for .lazyspec.toml via config schema command"]
  STORY_205 -->|implements| RFC_058
  ITERATION_289 -->|implements| STORY_205
  ITERATION_290 -->|implements| STORY_205
  style STORY_205 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-205-emit-json-schema-for-lazyspec-toml-via-config-schema-command.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/stories/STORY-205-emit-json-schema-for-lazyspec-toml-via-config-schema-command.md) · mirror, do not edit here</sub>
