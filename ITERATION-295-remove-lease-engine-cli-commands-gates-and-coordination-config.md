# ITERATION-295 — Remove lease engine, CLI commands, gates, and coordination config

🟢 `complete` · [[iteration|Iterations]] · 2026-07-16 · agent · edited 2026-07-16

> **Implements** [[STORY-208|STORY-208-remove-the-lease-subsystem]] Remove the lease subsystem 🟢
>
> **Blocks** [[ITERATION-296|ITERATION-296-purge-lease-traces-from-tui-web-docs-and-sync-readme-tables]] Purge lease traces from TUI-web-docs and sync README tables 🟢
>
> **Blocks** [[ITERATION-300|ITERATION-300-hoist-doc-ops-into-engine-ops-layer-and-dedupe-store-wiring]] Hoist doc ops into engine ops layer and dedupe store wiring 🟢

## Objective

Delete lease subsystem: engine, CLI commands, write gates, `[coordination]` config.

## Satisfies

[[STORY-208|STORY-208-remove-the-lease-subsystem]] AC1, AC2, AC3, AC4. AC5/AC6 deferred → next iteration.

## Context

- Scope + carve-outs: [[RFC-061|RFC-061-remove-residual-orchestration-leases-claiming-heartbeat]] ("What gets removed" / "Explicitly out of scope")
- Convention: CONVENTION principles 1, 6; [[DICTUM-001|DICTUM-001-idiomatic-rust]]/004
- Touch: `src/engine/lease.rs` (delete), `src/cli/lease.rs` (delete), `src/cli.rs` (Claim/Release/Leases/Heartbeat variants), `src/main.rs` (dispatch + 3 `check_lease_gate*` call sites), `src/engine/config.rs` (`CoordinationConfig`, `default_coordination_lease_duration`), `src/cli/init.rs` (default `[coordination]` emission), `src/engine.rs`/`src/cli.rs` module decls, lease tests

## Tasks

1. Delete `src/cli/lease.rs` + `src/engine/lease.rs`; remove module decls.
2. Remove 4 clap variants + main.rs dispatch arms + 3 gate call sites.
3. Strip `CoordinationConfig` from config.rs + init.rs default output.
4. Add test: config w/ stray `[coordination]` block parses clean ([[RFC-061|RFC-061-remove-residual-orchestration-leases-claiming-heartbeat]] Risks).
5. `cargo build && cargo test`. Fix fallout (imports, exhaustive matches).

## Out of scope

- TUI field, web, README, CHANGELOG → next iteration ([[STORY-208|STORY-208-remove-the-lease-subsystem]] AC5/AC6).
- `push_ref_with_lease`, `GitRefOps`, `git_ref_store.rs` — DO NOT TOUCH ([[RFC-061|RFC-061-remove-residual-orchestration-leases-claiming-heartbeat]] carve-out).

## Verification

`grep -ri "lease\|coordination\|claim\|heartbeat" src/engine src/cli src/main.rs` → only `push_ref_with_lease`/git-ref CAS hits remain.

---

## Relations

**Blocks**

- 🟢 [[ITERATION-296|ITERATION-296-purge-lease-traces-from-tui-web-docs-and-sync-readme-tables]] Purge lease traces from TUI-web-docs and sync README tables
- 🟢 [[ITERATION-300|ITERATION-300-hoist-doc-ops-into-engine-ops-layer-and-dedupe-store-wiring]] Hoist doc ops into engine ops layer and dedupe store wiring

**Implements**

- 🟢 [[STORY-208|STORY-208-remove-the-lease-subsystem]] Remove the lease subsystem

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_295["ITERATION-295 Remove lease engine, CLI commands, gates, and coordination config"]
  ITERATION_296["ITERATION-296 Purge lease traces from TUI-web-docs and sync README tables"]
  ITERATION_300["ITERATION-300 Hoist doc ops into engine ops layer and dedupe store wiring"]
  STORY_208["STORY-208 Remove the lease subsystem"]
  ITERATION_295 -->|implements| STORY_208
  ITERATION_295 -->|blocks| ITERATION_296
  ITERATION_295 -->|blocks| ITERATION_300
  style ITERATION_295 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-295-remove-lease-engine-cli-commands-gates-and-coordination-config.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/iterations/ITERATION-295-remove-lease-engine-cli-commands-gates-and-coordination-config.md) · mirror, do not edit here</sub>
