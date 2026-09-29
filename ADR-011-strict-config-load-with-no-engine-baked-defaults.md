# ADR-011 — Strict config load with no engine-baked defaults

🟢 `accepted` · [[adr|ADRs]] · 2026-06-18 · jkaloger · edited 2026-06-18
[[#config|Tag-config]] [[#architecture|Tag-architecture]]

> **Related to** [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] Unopinionated document types and relationships 🟢

## Context

The engine carries default types, rules, and (via the enum) relationships in code: `default_types()`, `default_rules()` (`src/engine/config.rs`). These defaults are applied as a silent fallback when config is absent. For the tool to be unopinionated about taxonomy, the load path must not inject an ontology the project did not declare.

## Decision

Load is strict. Missing `[[types]]` or `[[relationships]]` is a hard error, not a fallback. The engine carries no default types, relationships, or rules. The sole home for defaults is the config that `init` writes (and `fix` injects on migration). The strict-load error names the remedy (`init` for fresh projects, `fix` for existing ones).

Rejected: lenient fallback to builtins (weakest form of unopinionated — engine still owns a full default set) and a split policy (types strict, relationships lenient — inconsistent, two rules to reason about).

## Consequences

- Behavior of a fresh `init` project is unchanged, because `init` writes the same starter set the engine used to hardcode.
- Existing projects break on upgrade until migrated (none declare `[[relationships]]` yet) — handled by [[ADR-012|ADR-012-config-migration-via-fix-config-with-lenient-read]].
- Config is the single source of truth for taxonomy; no hidden defaults to reconcile against.

---

## Relations

**Related to**

- 🟢 [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] Unopinionated document types and relationships

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_011["ADR-011 Strict config load with no engine-baked defaults"]
  RFC_042["RFC-042 Unopinionated document types and relationships"]
  ADR_011 -->|related-to| RFC_042
  style ADR_011 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-011-strict-config-load-with-no-engine-baked-defaults.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/adrs/ADR-011-strict-config-load-with-no-engine-baked-defaults.md) · mirror, do not edit here</sub>
