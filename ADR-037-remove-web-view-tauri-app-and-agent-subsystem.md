# ADR-037 — Remove web view, Tauri app, and agent subsystem

🟢 `accepted` · [[adr|ADRs]] · 2026-09-20 · Jack Kaloger · edited 2026-09-20

> **Related to** [[STORY-214|STORY-214-deprecate-web-native-app-builds-in-ci]] Deprecate web/native app builds in CI 🟢
>
> **Supersedes** [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] ~~Read-only web view for lazyspec docs~~ ⚫
>
> **Supersedes** [[RFC-053|RFC-053-web-view-design-system-neo-swiss-industrial-information-design]] ~~Web view design system: Neo Swiss industrial information design~~ ⚫
>
> **Supersedes** [[RFC-054|RFC-054-native-macos-desktop-app-bundling-the-read-only-web-view]] ~~Native macOS desktop app bundling the read-only web view~~ ⚫
>
> **Supersedes** [[SPEC-019|SPEC-019-agent-integration]] ~~Agent Integration~~ ⚫
>
> **Supersedes** [[ADR-014|ADR-014-agentrunner-trait-as-subprocess-seam-with-claude-p-as-sole-v1-impl]] ~~AgentRunner trait as subprocess seam with claude -p as sole v1 impl~~ ⚫
>
> **Supersedes** [[ADR-015|ADR-015-agent-prompts-are-user-authored-templates-with-zero-engine-defaults]] ~~Agent prompts are user-authored templates with zero engine defaults~~ ⚫
>
> **Supersedes** [[ADR-016|ADR-016-per-type-opt-in-for-agent-mode-off-by-default]] ~~Per-type opt-in for agent mode, off by default~~ ⚫
>
> **Supersedes** [[ADR-017|ADR-017-two-run-modes-on-the-agent-runtime-seam-interactive-via-tui-terminal-handover]] ~~Interactive run mode via a configurable shell command and TUI terminal handover~~ ⚫
>
> **Supersedes** [[ADR-018|ADR-018-multi-document-agent-dispatch-is-single-launch-over-a-documents-render-scope-not-fan-out]] ~~Multi-document agent dispatch is single-launch over a documents render scope, not fan-out~~ ⚫
>
> **Supersedes** [[STORY-005|STORY-005-agent-workflow-skills]] ~~Agent Workflow Skills~~ ⚫
>
> **Supersedes** [[STORY-052|STORY-052-agent-management-screen]] ~~Agent management screen~~ ⚫
>
> **Supersedes** [[STORY-132|STORY-132-agent-runner-trait-and-headless-claude-implementation]] ~~Agent runner trait and headless Claude implementation~~ ⚫
>
> **Supersedes** [[STORY-133|STORY-133-prompt-templates-from-lazyspec-agents-with-minijinja-rendering]] ~~Prompt templates from .lazyspec/agents with minijinja rendering~~ ⚫
>
> **Supersedes** [[STORY-134|STORY-134-per-type-opt-in-config-for-agent-actions]] ~~Per-type opt-in config for agent actions~~ ⚫
>
> **Supersedes** [[STORY-135|STORY-135-template-driven-tui-agent-action-dialog]] ~~Template-driven TUI agent action dialog~~ ⚫
>
> **Supersedes** [[STORY-136|STORY-136-interactive-agent-run-mode-with-configurable-command]] ~~Interactive agent run mode with configurable command~~ ⚫
>
> **Supersedes** [[STORY-182|STORY-182-apply-the-neo-swiss-design-system-to-the-web-view]] ~~Apply the Neo-Swiss design system to the web view~~ ⚫
>
> **Supersedes** [[STORY-183|STORY-183-web-doc-page-renders-anchored-context-graph]] ~~Web doc page renders anchored context graph~~ ⚫
>
> **Supersedes** [[STORY-184|STORY-184-web-view-information-architecture-categorical-tag-color-responsive-app-chrome]] ~~Web view: information architecture, categorical tag color, responsive app chrome~~ ⚫
>
> **Supersedes** [[STORY-185|STORY-185-app-in-process-protocol-bridge-tauri-custom-scheme-over-the-web-router]] ~~App in-process protocol bridge: Tauri custom scheme over the web router~~ ⚫
>
> **Supersedes** [[STORY-186|STORY-186-native-app-project-selection-and-recents]] ~~Native app project selection and recents~~ ⚫
>
> **Supersedes** [[STORY-188|STORY-188-unsigned-macos-app-bundle]] ~~Unsigned macOS app bundle~~ ⚫
>
> **Supersedes** [[ITERATION-045|ITERATION-045-agent-execution-actions]] ~~Agent execution actions~~ ⚫
>
> **Supersedes** [[ITERATION-046|ITERATION-046-agent-dialog-and-keybinding]] ~~Agent dialog and keybinding~~ ⚫
>
> **Supersedes** [[ITERATION-047|ITERATION-047-agent-management-screen]] ~~Agent management screen~~ ⚫
>
> **Supersedes** [[ITERATION-181|ITERATION-181-agentrunner-trait-and-claudep-headless-implementation]] ~~AgentRunner trait and ClaudeP headless implementation~~ ⚫
>
> **Supersedes** [[ITERATION-182|ITERATION-182-prompt-template-discovery-and-minijinja-rendering]] ~~Prompt template discovery and minijinja rendering~~ ⚫
>
> **Supersedes** [[ITERATION-183|ITERATION-183-per-type-agent-opt-in-config-and-resolution]] ~~Per-type agent opt-in config and resolution~~ ⚫
>
> **Supersedes** [[ITERATION-184|ITERATION-184-template-driven-tui-agent-action-dialog]] ~~Template-driven TUI agent action dialog~~ ⚫
>
> **Supersedes** [[ITERATION-185|ITERATION-185-interactive-agent-run-mode-with-terminal-handover]] ~~Interactive agent run mode with terminal handover~~ ⚫
>
> **Supersedes** [[ITERATION-242|ITERATION-242-web-view-stylesheet-foundation-tokens-theming-embedded-fonts]] ~~Web view stylesheet foundation: tokens, theming, embedded fonts~~ ⚫
>
> **Supersedes** [[ITERATION-243|ITERATION-243-web-view-document-page-grid-metadata-status-encoding]] ~~Web view document page: grid, metadata, status encoding~~ ⚫
>
> **Supersedes** [[ITERATION-244|ITERATION-244-web-view-list-search-filter-and-graph-tree-styling]] ~~Web view list, search, filter, and graph tree styling~~ ⚫
>
> **Supersedes** [[ITERATION-245|ITERATION-245-web-view-nav-chrome-sidebar-back-link-clickable-tag-filter]] ~~Web view app shell: sidebar + header, back-link, clickable tag filter~~ ⚫
>
> **Supersedes** [[ITERATION-246|ITERATION-246-web-graph-view-pivot-picker-parity-with-tui]] ~~Web graph view pivot picker (parity with TUI)~~ ⚫
>
> **Supersedes** [[ITERATION-247|ITERATION-247-web-view-css-fixes-search-width-full-height-surface]] ~~Web view CSS fixes: search width, full-height surface~~ ⚫
>
> **Supersedes** [[ITERATION-248|ITERATION-248-web-doc-view-renders-anchored-context-graph-both-ways]] ~~Web doc view renders anchored context graph both ways~~ ⚫
>
> **Supersedes** [[ITERATION-249|ITERATION-249-list-rows-tags-and-status-color-with-deterministic-tag-hue]] ~~List rows: tags and status color with deterministic tag hue~~ ⚫
>
> **Supersedes** [[ITERATION-250|ITERATION-250-single-sidebar-ia-view-plus-shared-filter-pivot-sticky-header-remove-graph-rail]] ~~Single-sidebar IA: view plus shared filter/pivot, sticky header, remove graph rail~~ ⚫
>
> **Supersedes** [[ITERATION-251|ITERATION-251-full-height-collapsing-icon-rail-and-responsive-double-sidebar-reflow]] ~~Full-height collapsing icon rail and responsive double-sidebar reflow~~ ⚫
>
> **Supersedes** [[ITERATION-252|ITERATION-252-app-bridge-walking-skeleton-render-get-in-a-tauri-window-via-the-web-router]] ~~App bridge walking skeleton: render GET / in a Tauri window via the web router~~ ⚫
>
> **Supersedes** [[ITERATION-253|ITERATION-253-native-app-project-picker-and-launch-load]] ~~Native app project picker and launch-load~~ ⚫
>
> **Supersedes** [[ITERATION-254|ITERATION-254-native-app-recents-file-menu-and-project-switching]] ~~Native app recents, File menu, and project switching~~ ⚫
>
> **Supersedes** [[ITERATION-257|ITERATION-257-unsigned-macos-app-bundle-via-cargo-tauri-build]] ~~Unsigned macOS app bundle via cargo tauri build~~ ⚫

## Context

[[STORY-214|STORY-214-deprecate-web-native-app-builds-in-ci]] already pulled web/app out of CI and release. Source and cargo features stayed in tree — [[STORY-214|STORY-214-deprecate-web-native-app-builds-in-ci]] called that out as a separate decision, deferred, not forgotten.

Nothing reaches `web`, `app`, or `agent` code by default. `cargo check --no-default-features` builds clean today — proof the gating already isolates them. Web view (askama + axum + tokio) drew a Tauri app on top (`tauri`, `tauri-plugin-dialog`, `tower`, `http`, `dirs`, `tauri-build`); neither shipped since [[STORY-214|STORY-214-deprecate-web-native-app-builds-in-ci]]. Agent subsystem (`engine/agent.rs`, TUI agent dialogs) sits behind its own flag, unused, described only by draft docs ([[SPEC-019|SPEC-019-agent-integration]], [[ADR-015|ADR-015-agent-prompts-are-user-authored-templates-with-zero-engine-defaults]]/016/018) that were never finished because the feature never shipped either.

[[DICTUM-005|DICTUM-005-tech-stack]] names `agent` as its worked example of a feature gate. Once the flag goes, the example points at nothing.

## Decision

Remove `src/web/`, `src/app/`, `src/bin/lazyspec-app.rs`, `src/engine/agent.rs`, every `web`/`app`/`agent` cfg-gated call site in the TUI and CLI, and the matching Cargo.toml feature/dependency entries (tokio, axum, askama, tauri, tauri-plugin-dialog, tower, http, dirs, tauri-build). Remove the assets only those subsystems used: `templates/`, `static/`, `icons/`, `tauri.conf.json`, and the `tauri_build` call in `build.rs`. Amend [[DICTUM-005|DICTUM-005-tech-stack]] to drop `agent` as its feature-gate example. This closes the item [[STORY-214|STORY-214-deprecate-web-native-app-builds-in-ci]] deferred.

## Consequences

Smaller dependency tree, faster build, one less surface (web view) that TUI/CLI/web parity work had to account for. The draft doc family this code backed — [[SPEC-019|SPEC-019-agent-integration]], [[ADR-015|ADR-015-agent-prompts-are-user-authored-templates-with-zero-engine-defaults]]/016/018, [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]]/053/054, and the web/app story+iteration trees — stops describing code that exists and moves to superseded instead of rotting as accepted-but-false.

Real cost: `lazyspec skills` ships by default today through the app-adjacent path. Once `app` is gone, a bare `cargo install lazyspec` can no longer install skills — they ship only via the plugin going forward. Unlike the rest of this removal, that subcommand currently works for every installer; this is a genuine capability loss, not dead-code cleanup.

## Revisit when

- A read-only doc web view or native app becomes an actual requirement again, not a speculative one — write a fresh RFC, don't resurrect this code, it will have drifted from the current engine.
- Agent-assisted doc editing moves past draft spec into something teams actually want — same: new RFC/ADR, this implementation is gone and its assumptions (askama templates, the old CLI surface) won't hold.

## Amendments

- **2026-09-20** — The Consequences section's claimed regression ("a bare `cargo install lazyspec` can no longer install skills") does not hold: `lazyspec skills` and its embedded `skills/*/SKILL.md` content were never gated by `web`/`app`/`agent`, and `cargo package --list` confirms those files ship in the published crate regardless. No capability loss on that front from this removal. ([[STORY-290|STORY-290-remove-web-app-agent-source-and-cargo-features]])

---

## Relations

**Implemented by** — 1/1 complete

- 🟢 [[STORY-290|STORY-290-remove-web-app-agent-source-and-cargo-features]] Remove web/app/agent source and cargo features

**Related to**

- 🟢 [[STORY-214|STORY-214-deprecate-web-native-app-builds-in-ci]] Deprecate web/native app builds in CI

**Supersedes**

- ⚫ [[ADR-014|ADR-014-agentrunner-trait-as-subprocess-seam-with-claude-p-as-sole-v1-impl]] ~~AgentRunner trait as subprocess seam with claude -p as sole v1 impl~~
- ⚫ [[ADR-015|ADR-015-agent-prompts-are-user-authored-templates-with-zero-engine-defaults]] ~~Agent prompts are user-authored templates with zero engine defaults~~
- ⚫ [[ADR-016|ADR-016-per-type-opt-in-for-agent-mode-off-by-default]] ~~Per-type opt-in for agent mode, off by default~~
- ⚫ [[ADR-017|ADR-017-two-run-modes-on-the-agent-runtime-seam-interactive-via-tui-terminal-handover]] ~~Interactive run mode via a configurable shell command and TUI terminal handover~~
- ⚫ [[ADR-018|ADR-018-multi-document-agent-dispatch-is-single-launch-over-a-documents-render-scope-not-fan-out]] ~~Multi-document agent dispatch is single-launch over a documents render scope, not fan-out~~
- ⚫ [[ITERATION-045|ITERATION-045-agent-execution-actions]] ~~Agent execution actions~~
- ⚫ [[ITERATION-046|ITERATION-046-agent-dialog-and-keybinding]] ~~Agent dialog and keybinding~~
- ⚫ [[ITERATION-047|ITERATION-047-agent-management-screen]] ~~Agent management screen~~
- ⚫ [[ITERATION-181|ITERATION-181-agentrunner-trait-and-claudep-headless-implementation]] ~~AgentRunner trait and ClaudeP headless implementation~~
- ⚫ [[ITERATION-182|ITERATION-182-prompt-template-discovery-and-minijinja-rendering]] ~~Prompt template discovery and minijinja rendering~~
- ⚫ [[ITERATION-183|ITERATION-183-per-type-agent-opt-in-config-and-resolution]] ~~Per-type agent opt-in config and resolution~~
- ⚫ [[ITERATION-184|ITERATION-184-template-driven-tui-agent-action-dialog]] ~~Template-driven TUI agent action dialog~~
- ⚫ [[ITERATION-185|ITERATION-185-interactive-agent-run-mode-with-terminal-handover]] ~~Interactive agent run mode with terminal handover~~
- ⚫ [[ITERATION-242|ITERATION-242-web-view-stylesheet-foundation-tokens-theming-embedded-fonts]] ~~Web view stylesheet foundation: tokens, theming, embedded fonts~~
- ⚫ [[ITERATION-243|ITERATION-243-web-view-document-page-grid-metadata-status-encoding]] ~~Web view document page: grid, metadata, status encoding~~
- ⚫ [[ITERATION-244|ITERATION-244-web-view-list-search-filter-and-graph-tree-styling]] ~~Web view list, search, filter, and graph tree styling~~
- ⚫ [[ITERATION-245|ITERATION-245-web-view-nav-chrome-sidebar-back-link-clickable-tag-filter]] ~~Web view app shell: sidebar + header, back-link, clickable tag filter~~
- ⚫ [[ITERATION-246|ITERATION-246-web-graph-view-pivot-picker-parity-with-tui]] ~~Web graph view pivot picker (parity with TUI)~~
- ⚫ [[ITERATION-247|ITERATION-247-web-view-css-fixes-search-width-full-height-surface]] ~~Web view CSS fixes: search width, full-height surface~~
- ⚫ [[ITERATION-248|ITERATION-248-web-doc-view-renders-anchored-context-graph-both-ways]] ~~Web doc view renders anchored context graph both ways~~
- ⚫ [[ITERATION-249|ITERATION-249-list-rows-tags-and-status-color-with-deterministic-tag-hue]] ~~List rows: tags and status color with deterministic tag hue~~
- ⚫ [[ITERATION-250|ITERATION-250-single-sidebar-ia-view-plus-shared-filter-pivot-sticky-header-remove-graph-rail]] ~~Single-sidebar IA: view plus shared filter/pivot, sticky header, remove graph rail~~
- ⚫ [[ITERATION-251|ITERATION-251-full-height-collapsing-icon-rail-and-responsive-double-sidebar-reflow]] ~~Full-height collapsing icon rail and responsive double-sidebar reflow~~
- ⚫ [[ITERATION-252|ITERATION-252-app-bridge-walking-skeleton-render-get-in-a-tauri-window-via-the-web-router]] ~~App bridge walking skeleton: render GET / in a Tauri window via the web router~~
- ⚫ [[ITERATION-253|ITERATION-253-native-app-project-picker-and-launch-load]] ~~Native app project picker and launch-load~~
- ⚫ [[ITERATION-254|ITERATION-254-native-app-recents-file-menu-and-project-switching]] ~~Native app recents, File menu, and project switching~~
- ⚫ [[ITERATION-257|ITERATION-257-unsigned-macos-app-bundle-via-cargo-tauri-build]] ~~Unsigned macOS app bundle via cargo tauri build~~
- ⚫ [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] ~~Read-only web view for lazyspec docs~~
- ⚫ [[RFC-053|RFC-053-web-view-design-system-neo-swiss-industrial-information-design]] ~~Web view design system: Neo Swiss industrial information design~~
- ⚫ [[RFC-054|RFC-054-native-macos-desktop-app-bundling-the-read-only-web-view]] ~~Native macOS desktop app bundling the read-only web view~~
- ⚫ [[SPEC-019|SPEC-019-agent-integration]] ~~Agent Integration~~
- ⚫ [[STORY-005|STORY-005-agent-workflow-skills]] ~~Agent Workflow Skills~~
- ⚫ [[STORY-052|STORY-052-agent-management-screen]] ~~Agent management screen~~
- ⚫ [[STORY-132|STORY-132-agent-runner-trait-and-headless-claude-implementation]] ~~Agent runner trait and headless Claude implementation~~
- ⚫ [[STORY-133|STORY-133-prompt-templates-from-lazyspec-agents-with-minijinja-rendering]] ~~Prompt templates from .lazyspec/agents with minijinja rendering~~
- ⚫ [[STORY-134|STORY-134-per-type-opt-in-config-for-agent-actions]] ~~Per-type opt-in config for agent actions~~
- ⚫ [[STORY-135|STORY-135-template-driven-tui-agent-action-dialog]] ~~Template-driven TUI agent action dialog~~
- ⚫ [[STORY-136|STORY-136-interactive-agent-run-mode-with-configurable-command]] ~~Interactive agent run mode with configurable command~~
- ⚫ [[STORY-182|STORY-182-apply-the-neo-swiss-design-system-to-the-web-view]] ~~Apply the Neo-Swiss design system to the web view~~
- ⚫ [[STORY-183|STORY-183-web-doc-page-renders-anchored-context-graph]] ~~Web doc page renders anchored context graph~~
- ⚫ [[STORY-184|STORY-184-web-view-information-architecture-categorical-tag-color-responsive-app-chrome]] ~~Web view: information architecture, categorical tag color, responsive app chrome~~
- ⚫ [[STORY-185|STORY-185-app-in-process-protocol-bridge-tauri-custom-scheme-over-the-web-router]] ~~App in-process protocol bridge: Tauri custom scheme over the web router~~
- ⚫ [[STORY-186|STORY-186-native-app-project-selection-and-recents]] ~~Native app project selection and recents~~
- ⚫ [[STORY-188|STORY-188-unsigned-macos-app-bundle]] ~~Unsigned macOS app bundle~~

<sub>Source: [docs/adrs/ADR-037-remove-web-view-tauri-app-and-agent-subsystem.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/adrs/ADR-037-remove-web-view-tauri-app-and-agent-subsystem.md) · mirror, do not edit here</sub>
