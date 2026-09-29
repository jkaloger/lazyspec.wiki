# ADR-012 — Config migration via fix --config with lenient read

🟢 `accepted` · [[adr|ADRs]] · 2026-06-18 · jkaloger · edited 2026-06-18
[[#config|Tag-config]] [[#migration|Tag-migration]] [[#cli|Tag-cli]]

> **Related to** [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] Unopinionated document types and relationships 🟢

## Context

Strict load ([[ADR-011|ADR-011-strict-config-load-with-no-engine-baked-defaults]]) breaks every existing project on upgrade: none declare `[[relationships]]`, and the 4 builtins were implicit. There is a chicken-and-egg: if every command hard-errors on missing config, no command can read the project to repair it. `init` refuses when `.lazyspec.toml` exists (`src/cli/init.rs:10`, scaffold-only); `fix` already exists to repair incomplete document frontmatter.

## Decision

Extend `fix` to repair config, one layer up from its existing remit. `fix` gains a `--config` flag that scopes it to config-only (skip documents) and uses a lenient config read that bypasses strict load, injecting the standard `[[relationships]]`/`[[rules]]` blocks. `init` stays fresh-scaffold-only. The strict-load error directs users to `fix`.

Rejected: making `init` merge-aware (overloads scaffold semantics with augment) and a dedicated `migrate` command (a third config-writing surface alongside `init` and `fix`).

## Consequences

- Single-command upgrade: `lazyspec fix --config` (preview with `--dry-run`).
- A lenient config read path now exists alongside strict load, used only by `fix`; mirrors how `fix` already tolerates broken frontmatter that normal load rejects.
- The standard migration blocks live in the `fix`/`init` template — the one sanctioned home for defaults under [[ADR-011|ADR-011-strict-config-load-with-no-engine-baked-defaults]].

---

## Relations

**Related to**

- 🟢 [[ADR-032|ADR-032-edge-migration-by-translating-rewrite-in-fix-config]] Edge migration by translating rewrite in fix --config
- 🟢 [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] Unopinionated document types and relationships

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_012["ADR-012 Config migration via fix --config with lenient read"]
  ADR_032["ADR-032 Edge migration by translating rewrite in fix --config"]
  RFC_042["RFC-042 Unopinionated document types and relationships"]
  ADR_012 -->|related-to| RFC_042
  ADR_032 -->|related-to| ADR_012
  style ADR_012 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-012-config-migration-via-fix-config-with-lenient-read.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/adrs/ADR-012-config-migration-via-fix-config-with-lenient-read.md) · mirror, do not edit here</sub>
