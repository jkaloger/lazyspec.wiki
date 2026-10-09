# ITERATION-307 — Remove release asset uploads and tauri build from publish workflow

🟢 `complete` · [[iteration|Iterations]] · 2026-07-17 · agent · edited 2026-07-17

> **Implements** [[STORY-214|STORY-214-deprecate-web-native-app-builds-in-ci]] Deprecate web/native app builds in CI 🟢

## Objective

Delete `upload-assets` job from publish.yml — no binaries on GitHub releases (immutable), no tauri build. crates.io stays the artifact channel.

## Satisfies

[[STORY-214|STORY-214-deprecate-web-native-app-builds-in-ci]] AC1–AC4.

## Context

- Touch: `.github/workflows/publish.yml` — whole `upload-assets` job (:68-164): nix build, CLI tarball + `gh release upload --clobber`, `cargo tauri build --features app` + app zip
- Keep: `publish-release` (release-plz → crates.io) + `publish-pr` jobs; `publish-release` job `outputs` block only feeds `upload-assets` — drop it too
- Releases immutable: no post-release asset mutation

## Tasks

1. Delete `upload-assets` job; drop now-unused `outputs` from `publish-release`.
2. README: drop release-binary/native-app install mentions; deprecation note; crates.io install path. `app`/`web` features + `src/app`, `src/web`, `src/bin/lazyspec-app.rs` stay.
3. `actionlint`/yaml sanity check if available; else careful review.

## Out of scope

Deleting app/web code or cargo features. ci.yml (no app build there).

## Verification

publish.yml parses; `grep -riE 'tauri|release upload' .github/` → none.

---

## Relations

**Implements**

- 🟢 [[STORY-214|STORY-214-deprecate-web-native-app-builds-in-ci]] Deprecate web/native app builds in CI

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_307["ITERATION-307 Remove release asset uploads and tauri build from publish workflow"]
  STORY_214["STORY-214 Deprecate web/native app builds in CI"]
  ITERATION_307 -->|implements| STORY_214
  style ITERATION_307 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-307-remove-release-asset-uploads-and-tauri-build-from-publish-workflow.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/iterations/ITERATION-307-remove-release-asset-uploads-and-tauri-build-from-publish-workflow.md) · mirror, do not edit here</sub>
