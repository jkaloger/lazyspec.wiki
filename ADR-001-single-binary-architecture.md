# ADR-001 — Single Binary Architecture

🟢 `accepted` · [[adr|ADRs]] · 2026-03-04 · jkaloger · edited 2026-03-27
[[#architecture|Tag-architecture]]

> **Related to** [[RFC-001|RFC-001-my-first-rfc]] Core Document Management Tool 🟢

## Context

lazyspec needs both a CLI for scripting/agent use and a TUI for interactive browsing. These could be separate binaries, a library with separate frontends, or a single binary.

## Decision

Single binary with shared engine. No arguments launches the TUI. Subcommands run CLI operations.

The engine module contains the document model, store, config parsing, and template rendering. CLI and TUI modules are thin consumers that compose engine primitives. This means the store, document model, and validation logic are written once and shared.

## Consequences

- One `cargo install` gets both interfaces
- Engine changes automatically apply to both CLI and TUI
- Binary size is larger than it would be with separate binaries (includes ratatui even when running CLI commands)
- Testing is simpler since engine logic is tested independently of either interface

---

## Relations

**Related to**

- 🟢 [[RFC-001|RFC-001-my-first-rfc]] Core Document Management Tool

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_001["ADR-001 Single Binary Architecture"]
  RFC_001["RFC-001 Core Document Management Tool"]
  ADR_001 -->|related-to| RFC_001
  style ADR_001 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-001-single-binary-architecture.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/adrs/ADR-001-single-binary-architecture.md) · mirror, do not edit here</sub>
