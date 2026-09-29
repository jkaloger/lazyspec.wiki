# STORY-290 — Remove web/app/agent source and cargo features

🟢 `complete` · [[story|Stories]] · 2026-09-20 · Jack Kaloger · edited 2026-09-20

> **Implements** [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]] Remove web view, Tauri app, and agent subsystem 🟢

## Value

As a lazyspec maintainer, the tree matches what [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]] decided — no `web`/`app`/`agent` cfg gates, no dead deps, no docs describing code that no longer exists.

## Acceptance Criteria

- AC1: `src/web/`, `src/app/`, `src/bin/lazyspec-app.rs`, `src/engine/agent.rs` deleted. Every `#[cfg(feature = "web"/"app"/"agent")]` site in `src/cli.rs`, `src/main.rs`, `src/tui/**` removed (code kept, gate dropped, or code deleted if the gate was its only reason to exist).
- AC2: Cargo.toml drops the `web`, `app`, `agent` feature entries and the tokio, axum, askama, tauri, tauri-plugin-dialog, tower, http, dirs, tauri-build dependency entries (incl. the tower/http dev-dependency entries whose only consumers were web-gated tests). `templates/`, `static/`, `icons/`, `tauri.conf.json` deleted; `build.rs` loses its `tauri_build::build()` call.
- AC3: `tests/integration/web_serve_test.rs`, `tui_agent_dialog_test.rs`, `tui_agent_management_test.rs` deleted; scattered gated blocks in `tests/integration/{main,surface_parity_test,tui_graph_test,tui_view_mode_test}.rs` removed.
- AC4: `gate.sh` no longer builds or tests `--features web`; header comment updated to match.
- AC5: README reflects the smaller CLI surface (no `lazyspec-app` binary, no web serve command). CHANGELOG gets an entry.
- AC6: `cargo build`, `cargo test`, `cargo clippy --all-targets -- -D warnings` all pass with the new (smaller) default feature set.
- AC7: Doc sweep — [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]], [[RFC-053|RFC-053-web-view-design-system-neo-swiss-industrial-information-design]], [[RFC-054|RFC-054-native-macos-desktop-app-bundling-the-read-only-web-view]], [[SPEC-019|SPEC-019-agent-integration]], [[ADR-014|ADR-014-agentrunner-trait-as-subprocess-seam-with-claude-p-as-sole-v1-impl]], [[ADR-015|ADR-015-agent-prompts-are-user-authored-templates-with-zero-engine-defaults]], [[ADR-016|ADR-016-per-type-opt-in-for-agent-mode-off-by-default]], [[ADR-017|ADR-017-two-run-modes-on-the-agent-runtime-seam-interactive-via-tui-terminal-handover]], [[ADR-018|ADR-018-multi-document-agent-dispatch-is-single-launch-over-a-documents-render-scope-not-fan-out]], [[STORY-005|STORY-005-agent-workflow-skills]], [[STORY-051|STORY-051-agent-invocation-from-tui]]/052/053, STORY-132-136, [[STORY-182|STORY-182-apply-the-neo-swiss-design-system-to-the-web-view]]/183/184, [[STORY-185|STORY-185-app-in-process-protocol-bridge-tauri-custom-scheme-over-the-web-router]]/186/188, and their iteration trees (ITERATION-045-048, 149, 181, 183-185, 200, 242-254, 257) moved to `superseded`, linked `superseded-by` [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]]. Cross-cutting parity iterations (284, 296, 307, 322, 351, 364, 378, 416, 417, 445) get their web mention trimmed, not superseded.
- AC8: [[DICTUM-005|DICTUM-005-tech-stack]] amended to drop `agent` as its feature-gate worked example.

## Out of scope

[[STORY-262|STORY-262-derive-agent-type-boundaries-from-the-edge-table]] and [[STORY-285|STORY-285-route-agent-edits-through-the-cli-and-inject-their-specs]] — flagged as possibly agent-doc-adjacent, need a human read before deciding whether they're touched. Reservations (`engine/reservation.rs`, `cli/reservations.rs`) — confirmed no agent-id usage, stay untouched. tree-sitter, image/ratatui-image, reqwest, keyring — live deps, not part of this removal.

---

## Relations

**Implements**

- 🟢 [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]] Remove web view, Tauri app, and agent subsystem

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_037["ADR-037 Remove web view, Tauri app, and agent subsystem"]
  STORY_290["STORY-290 Remove web/app/agent source and cargo features"]
  STORY_290 -->|implements| ADR_037
  style STORY_290 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-290-remove-web-app-agent-source-and-cargo-features.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/stories/STORY-290-remove-web-app-agent-source-and-cargo-features.md) · mirror, do not edit here</sub>
