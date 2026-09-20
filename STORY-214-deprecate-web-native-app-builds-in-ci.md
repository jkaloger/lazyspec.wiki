# STORY-214 — Deprecate web/native app builds in CI

🟢 `complete` · [[story|Stories]] · 2026-07-17 · agent · edited 2026-07-18

## Value

As a lazyspec maintainer, CI publishes no binary assets to GitHub releases — releases are immutable (no post-release `--clobber` uploads), and the failing tauri app build is gone. Install path is crates.io (release-plz publish).

## Acceptance Criteria

- AC1: `publish.yml` has no `upload-assets` job — no `cargo tauri build`, no CLI tarball uploads, no `gh release upload --clobber`.
- AC2: release-plz release + release-PR jobs unchanged; crates.io publish remains the artifact channel.
- AC3: README no longer advertises release binaries or the native app; notes deprecation.
- AC4: `app`/`web` cargo features and `src/app`, `src/web`, `src/bin/lazyspec-app.rs` stay in-tree (code deprecated, not deleted).

## Out of scope

Deleting the app/web source code or cargo features — separate decision.

---

## Relations

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-307|ITERATION-307-remove-release-asset-uploads-and-tauri-build-from-publish-workflow]] Remove release asset uploads and tauri build from publish workflow

**Related to**

- 🟢 [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]] Remove web view, Tauri app, and agent subsystem

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_037["ADR-037 Remove web view, Tauri app, and agent subsystem"]
  ITERATION_307["ITERATION-307 Remove release asset uploads and tauri build from publish workflow"]
  STORY_214["STORY-214 Deprecate web/native app builds in CI"]
  ADR_037 -->|related-to| STORY_214
  ITERATION_307 -->|implements| STORY_214
  style STORY_214 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-214-deprecate-web-native-app-builds-in-ci.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/stories/STORY-214-deprecate-web-native-app-builds-in-ci.md) · mirror, do not edit here</sub>
