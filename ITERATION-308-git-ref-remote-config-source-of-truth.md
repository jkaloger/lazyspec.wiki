# ITERATION-308 — Git-ref remote config source of truth

🟢 `complete` · [[iteration|Iterations]] · 2026-07-17 · agent · edited 2026-07-17

> **Implements** [[STORY-218|STORY-218-git-ref-stores-are-live-by-default]] Git-ref stores are live by default 🟢
>
> **Blocks** [[ITERATION-309|ITERATION-309-push-git-ref-mutations-to-configured-remote]] Push git-ref mutations to configured remote 🟢

## Objective

One config source of truth for git-ref remote; `GitRefStore` carries it; fetch stops hardcoding `origin`.

## Satisfies

[[STORY-218|STORY-218-git-ref-stores-are-live-by-default]] AC1. ([[AUDIT-019|AUDIT-019-git-ref-store-liveness-remote-by-default-2026-07-17]] F2)

## Context

- Struct no remote: `src/engine/git_ref_store.rs:32-37`
- Hardcode: `src/main.rs:141` (`"origin"` → `fetch::run`)
- Precedent: `ReservedConfig.remote` (`src/engine/config.rs:77-87`, default `origin`)
- Construction sites: `store_dispatch.rs:2359-2364`, `ops/create.rs:190-195`, `event_loop.rs:119-124`, `ops/link.rs:~715-737`

## Tasks

1. Config: git-ref remote field (e.g. `[git-ref] remote = "origin"`), default `origin`. Parse + `config --json` + `config_write` round-trip.
2. `GitRefStore.remote: String`; thread through all 4 construction sites.
3. `main.rs` fetch: resolve remote from config, drop literal.
4. Tests: config default, override honoured by fetch + store construction. `cargo test`.

## Out of scope

Pushing (next iteration). Reservation remote unification (keep `ReservedConfig.remote` separate for now).

## Verification

`cargo test`. `grep -n '"origin"' src/main.rs` → none.

---

## Relations

**Blocks**

- 🟢 [[ITERATION-309|ITERATION-309-push-git-ref-mutations-to-configured-remote]] Push git-ref mutations to configured remote

**Implements**

- 🟢 [[STORY-218|STORY-218-git-ref-stores-are-live-by-default]] Git-ref stores are live by default

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_308["ITERATION-308 Git-ref remote config source of truth"]
  ITERATION_309["ITERATION-309 Push git-ref mutations to configured remote"]
  STORY_218["STORY-218 Git-ref stores are live by default"]
  ITERATION_308 -->|implements| STORY_218
  ITERATION_308 -->|blocks| ITERATION_309
  style ITERATION_308 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-308-git-ref-remote-config-source-of-truth.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/iterations/ITERATION-308-git-ref-remote-config-source-of-truth.md) · mirror, do not edit here</sub>
