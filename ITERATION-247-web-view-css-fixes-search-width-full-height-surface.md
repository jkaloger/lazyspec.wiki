# ITERATION-247 — Web view CSS fixes: search width, full-height surface

⚫ `superseded` · [[iteration|Iterations]] · 2026-07-01 · agent · edited 2026-09-20

> **Implements** [[STORY-182|STORY-182-apply-the-neo-swiss-design-system-to-the-web-view]] ~~Apply the Neo-Swiss design system to the web view~~ ⚫

<!-- intent: plan the concrete changes that satisfy a story's acceptance criteria -->

## Changes
<!-- guidance: the task breakdown; exact files, functions, and edits to make -->

Three web-view CSS bugs. All in `static/lazyspec.css`. No engine/TUI/CLI touch (web presentation only).

**Bug 1 — search bar wider than filters/rows below.**
Root cause: `input[type="search"]` (`:437`) = `max-width: var(--page-max)` + `width:100%`, box edge at page-max. Siblings `body>h1` (`:424`), `#filters` (`:457`), `#doc-list` (`:489`) = same `max-width` BUT also `padding: ... var(--page-pad)` (`--page-pad` = `clamp(16px,5vw,64px)`), so their content inset page-pad inside page-max. Search not inset → overhangs content column ≤64px/side.
Fix: inset search to same column.
```css
input[type="search"] {
  width: calc(100% - 2 * var(--page-pad));
  max-width: calc(var(--page-max) - 2 * var(--page-pad));
  /* keep margin-inline:auto + rest */
}
```

**Bug 2+3 — doc view dark below content + bg not full height.** Same defect.
Root cause: `body` (`:148`) sets `background: var(--surface)` but neither `html` nor `body` sets `min-height`; no `color-scheme` declared. Short doc → content < viewport → area below shows root/canvas, renders dark on device. Confirmed: doc-view-only + below-content-only (list page same defect, masked by tall content).
Fix: anchor surface to full height on root + declare scheme.
```css
:root { color-scheme: light dark; }
html  { min-height: 100%; background: var(--surface); }
```
Place `color-scheme` inside existing `:root` block (`:17`). Add `html` rule near `html{-webkit-text-size-adjust}` (`:144`).

## Test Plan
<!-- guidance: the checks the build phase must pass; one per acceptance criterion -->

- Manual (browser, no headless render avail): list page `/` — search field left/right edges align with filter labels + table rows at wide AND narrow viewport.
- Doc page `/doc/<short-doc>` light device: full viewport surface light, no dark strip below content.
- Doc page tall doc: unchanged.
- `cargo build --features web` clean; existing `tests/integration/web_serve_test.rs` green (no markup change → no test change).

## Notes
<!-- guidance: constraints, gotchas, and decisions that bound the implementation -->

- CSS-only. No template, route, or engine edit → TUI/CLI parity N/A (pure web styling).
- `calc()` with `clamp()` var valid; aligns on wide (capped page-max−2·pad) and narrow (100%−2·pad gutter).
- Setting `html` bg explicitly + `min-height:100%` makes the exposed-canvas color moot; bug 2 resolved regardless of why canvas read dark.
- `color-scheme: light dark` also aligns UA scrollbar/chrome to active scheme.

---

## Relations

**Implements**

- ⚫ [[STORY-182|STORY-182-apply-the-neo-swiss-design-system-to-the-web-view]] ~~Apply the Neo-Swiss design system to the web view~~

**Superseded by**

- 🟢 [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]] Remove web view, Tauri app, and agent subsystem

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_037["ADR-037 Remove web view, Tauri app, and agent subsystem"]
  ITERATION_247["ITERATION-247 Web view CSS fixes: search width, full-height surface"]
  STORY_182["STORY-182 Apply the Neo-Swiss design system to the web view"]
  ITERATION_247 -->|implements| STORY_182
  ADR_037 -->|supersedes| ITERATION_247
  style ITERATION_247 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-247-web-view-css-fixes-search-width-full-height-surface.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/iterations/ITERATION-247-web-view-css-fixes-search-width-full-height-surface.md) · mirror, do not edit here</sub>
