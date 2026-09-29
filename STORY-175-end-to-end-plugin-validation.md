# STORY-175 — End-to-end plugin validation

🟢 `complete` · [[story|Stories]] · 2026-06-29 · jkaloger · edited 2026-06-29

> **Implements** [[RFC-051|RFC-051-package-skills-and-convention-hook-as-a-claude-code-plugin]] Package skills and convention hook as a Claude Code plugin 🟢

## Story

As a maintainer, I want an end-to-end proof that the plugin installs and works from a clean project, so that the RFC's `source: "."` + `strict: false` assumption is verified before the integration is relied on.

Depends on S1 and S2 (both must exist to validate the full bundle).

## Scope

- Install the plugin into a scratch project via `/plugin marketplace add jkaloger/lazyspec` + `/plugin install lazyspec@lazyspec`.
- Confirm all ten skills resolve in the scratch project.
- Confirm the `UserPromptSubmit` convention hook fires on prompt submit (preamble injected) when the scratch project has a `.lazyspec.toml`.
- Confirm the loader picks up root `skills/` AND `hooks/hooks.json` under `source: "."` + `strict: false`.

## Out of scope

- Fixing any divergence between the embedded skill set (8) and on-disk set (10) — noted as a follow-up risk, not this story.

## Acceptance criteria

- Scratch project install succeeds with the two `/plugin` commands.
- All ten skills (`lazy`, `scaffold`, `co-write`, `generate`, `advance`, `execute`, `review`, `systematic-debugging`, `configure-type`, `create-audit`) are listed/usable after install.
- With a `.lazyspec.toml` present, a submitted prompt shows the convention preamble injected.
- The root-as-plugin config (`source: "."` + `strict: false`) is confirmed to load both `skills/` and `hooks/hooks.json` — this is the RFC's gating risk for acceptance.

---

## Relations

**Blocked by**

- 🟢 [[STORY-172|STORY-172-plugin-shell-manifest-and-same-repo-marketplace]] Plugin shell: manifest and same-repo marketplace
- 🟢 [[STORY-173|STORY-173-convention-hook-via-hooks-json]] Convention hook via hooks.json

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-235|ITERATION-235-end-to-end-plugin-install-validation]] End-to-end plugin install validation

**Implements**

- 🟢 [[RFC-051|RFC-051-package-skills-and-convention-hook-as-a-claude-code-plugin]] Package skills and convention hook as a Claude Code plugin

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_235["ITERATION-235 End-to-end plugin install validation"]
  RFC_051["RFC-051 Package skills and convention hook as a Claude Code plugin"]
  STORY_172["STORY-172 Plugin shell: manifest and same-repo marketplace"]
  STORY_173["STORY-173 Convention hook via hooks.json"]
  STORY_175["STORY-175 End-to-end plugin validation"]
  STORY_175 -->|implements| RFC_051
  ITERATION_235 -->|implements| STORY_175
  STORY_172 -->|blocks| STORY_175
  STORY_173 -->|blocks| STORY_175
  style STORY_175 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-175-end-to-end-plugin-validation.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/stories/STORY-175-end-to-end-plugin-validation.md) · mirror, do not edit here</sub>
