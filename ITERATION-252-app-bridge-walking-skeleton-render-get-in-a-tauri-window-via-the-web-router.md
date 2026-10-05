# ITERATION-252 — App bridge walking skeleton: render GET / in a Tauri window via the web router

⚫ `superseded` · [[iteration|Iterations]] · 2026-07-01 · unknown · edited 2026-09-20

> **Implements** [[STORY-185|STORY-185-app-in-process-protocol-bridge-tauri-custom-scheme-over-the-web-router]] ~~App in-process protocol bridge: Tauri custom scheme over the web router~~ ⚫

## Objective

A Tauri window renders `GET /` from a hardcoded project by driving the webview through the existing `web::server::router` in-process, with no TCP port bound.

## Satisfies

[[STORY-185|STORY-185-app-in-process-protocol-bridge-tauri-custom-scheme-over-the-web-router]] AC1–AC8.

## Context

- Story + ACs: [[STORY-185|STORY-185-app-in-process-protocol-bridge-tauri-custom-scheme-over-the-web-router]] (`implements` [[RFC-054|RFC-054-native-macos-desktop-app-bundling-the-read-only-web-view]]).
- Bridge design, runtime split, custom-scheme rationale: [[RFC-054|RFC-054-native-macos-desktop-app-bundling-the-read-only-web-view]] §Design "The in-process bridge".
- Router seam to consume as-is: `src/web/server.rs:42` — `web::server::router(state: AppState) -> axum::Router`, a `tower::Service` already driven via `tower::ServiceExt::oneshot` in that file's tests.
- Static routes to service through the scheme: `/static/lazyspec.css`, `/static/fonts/{name}` (`src/web/assets.rs`).
- `AppState`/`Store` construction to mirror: how `serve` builds state in `src/web/server.rs` and its call site in `src/main.rs`.
- Feature wiring: `Cargo.toml` (`[features]`, `notify`/`tokio`/`axum` already present).

## Principles / conventions

- Convention doc (layering): `app -> web -> engine`, never `app -> tui`/`cli` (principle 3).
- Rust ecosystem norms for the async surface + feature gating (principle 5); no indirection before a second consumer (principle 6).

## Tasks

1. Add an `app` cargo feature to `Cargo.toml`: `app = ["web", "dep:tauri", ...]`; add `tauri` (+ any `tauri-build`) as optional deps. Confirm default/`web`/`cli`/`tui` builds pull no Tauri (AC1, AC2).
2. Create `src/app/mod.rs` (module gated `#[cfg(feature = "app")]`), exposing `app::run()` as the entry point. Record the bin-vs-conditional-`main.rs` choice inline where the RFC left it open.
3. In `app::run()`, build an app-owned multi-thread tokio runtime distinct from Tauri's AppKit main-thread event loop; keep the runtime boundary inside the module (AC7).
4. Load a hardcoded project path via `Store::load` into `Arc<Store>` and construct `AppState` the same way `serve` does (AC8).
5. Register a Tauri custom URI scheme (e.g. `lazyspec://`); point the webview at `lazyspec://localhost/` on launch.
6. Implement the protocol handler: adapt the webview `http::Request` → `web::server::router` (`tower::Service`, `.call`/`oneshot`) → `http::Response`, awaited on the app runtime; route `/static/*` through the same path (AC5, AC6). Reimplement no route.
7. Open the window; verify it renders the [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] list identical to `serve`'s `GET /` (AC3), and that no TCP port / loopback socket is bound while running (AC4).

## Out of scope

- Folder picker, `.lazyspec/` validation, recents, File menu — [[STORY-186|STORY-186-native-app-project-selection-and-recents]] (path is hardcoded here).
- `notify` watcher, `Arc<Store>` swap, live reload — [[STORY-187|STORY-187-app-live-reload-via-a-web-reachable-file-watcher]].
- `cargo tauri build`, embedded-asset bundle, unsigned `.app` — [[STORY-188|STORY-188-unsigned-macos-app-bundle]].
- Code signing / notarization; Windows/Linux; auth (no socket bound); any edit/write path.
- Any change to `web::server::router`, routes, or templates — consumed as-is.

## Verification

- Launch with `--features app` → window shows the document list; `lsof`/`netstat` shows no bound TCP port for the process while the window is open (AC3, AC4).
- `cargo build` (no `--features app`) and `cargo build --features web` succeed with no Tauri in the dependency tree (AC1, AC2).

---

## Relations

**Implements**

- ⚫ [[STORY-185|STORY-185-app-in-process-protocol-bridge-tauri-custom-scheme-over-the-web-router]] ~~App in-process protocol bridge: Tauri custom scheme over the web router~~

**Superseded by**

- 🟢 [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]] Remove web view, Tauri app, and agent subsystem

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_037["ADR-037 Remove web view, Tauri app, and agent subsystem"]
  ITERATION_252["ITERATION-252 App bridge walking skeleton: render GET / in a Tauri window via the web router"]
  STORY_185["STORY-185 App in-process protocol bridge: Tauri custom scheme over the web router"]
  ITERATION_252 -->|implements| STORY_185
  ADR_037 -->|supersedes| ITERATION_252
  style ITERATION_252 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-252-app-bridge-walking-skeleton-render-get-in-a-tauri-window-via-the-web-router.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/iterations/ITERATION-252-app-bridge-walking-skeleton-render-get-in-a-tauri-window-via-the-web-router.md) · mirror, do not edit here</sub>
