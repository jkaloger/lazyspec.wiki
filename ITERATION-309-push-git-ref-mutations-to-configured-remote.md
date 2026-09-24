# ITERATION-309 — Push git-ref mutations to configured remote

🟢 `complete` · [[iteration|Iterations]] · 2026-07-17 · agent · edited 2026-07-17

> **Implements** [[STORY-218|STORY-218-git-ref-stores-are-live-by-default]] Git-ref stores are live by default 🟢
>
> **Blocks** [[ITERATION-310|ITERATION-310-cross-clone-safe-git-ref-number-allocation]] Cross-clone-safe git-ref number allocation 🟢

## Objective

Every git-ref mutation pushes to configured remote; TUI edit paths included; offline behaviour defined; README updated.

## Satisfies

[[STORY-218|STORY-218-git-ref-stores-are-live-by-default]] AC2, AC4, AC5. ([[AUDIT-019|AUDIT-019-git-ref-store-liveness-remote-by-default-2026-07-17]] F1, F4, F5)

## Context

- Depends: remote-config iteration (store carries `remote`)
- Mutations local-only: `src/engine/git_ref_store.rs:100-355` (create/update/set_provenance/delete/sync_tags)
- Client ops exist unused: `push_ref`/`push_ref_with_lease`/`delete_remote_ref` (`src/engine/git_ref.rs:216-278`)
- Bypass paths: `try_push_git_ref_edit` (`event_loop.rs:119-127`), `sync_git_ref_link_edit` (`ops/link.rs:~710-737`, inline `GitCli`)
- Unreachable-remote precedent: `reservation.rs:57-67`
- README contradiction: `README.md:863-865` ("no automatic remote push")

## Tasks

1. `create` → `push_ref` after local commit. `update`/`set_provenance`/`sync_tags` → `push_ref_with_lease(remote, refname, new_sha, Some(old_sha))` after CAS; lease rejection surfaces as existing conflict error. `delete` → `delete_remote_ref`.
2. Route TUI body-edit + link-edit through push-enabled store methods (kill inline `GitCli` path in `ops/link.rs`).
3. Offline: mutation succeeds locally, push failure → warning w/ retry hint (matches reservation fallback shape); consistent across all mutations. Fake-client test.
4. Fake-client tests: push per mutation, lease args, delete. `cargo test`.
5. README `:863-865` rewrite: live by default, offline semantics.

## Out of scope

Number allocation (next iteration). Live on/off toggle ([[AUDIT-019|AUDIT-019-git-ref-store-liveness-remote-by-default-2026-07-17]] F6 — not until requested).

## Verification

`cargo test`. Manual: git-ref doc update → `git ls-remote origin 'refs/lazyspec/*'` shows new SHA.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-308|ITERATION-308-git-ref-remote-config-source-of-truth]] Git-ref remote config source of truth

**Blocks**

- 🟢 [[ITERATION-310|ITERATION-310-cross-clone-safe-git-ref-number-allocation]] Cross-clone-safe git-ref number allocation

**Implements**

- 🟢 [[STORY-218|STORY-218-git-ref-stores-are-live-by-default]] Git-ref stores are live by default

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_308["ITERATION-308 Git-ref remote config source of truth"]
  ITERATION_309["ITERATION-309 Push git-ref mutations to configured remote"]
  ITERATION_310["ITERATION-310 Cross-clone-safe git-ref number allocation"]
  STORY_218["STORY-218 Git-ref stores are live by default"]
  ITERATION_309 -->|implements| STORY_218
  ITERATION_309 -->|blocks| ITERATION_310
  ITERATION_308 -->|blocks| ITERATION_309
  style ITERATION_309 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-309-push-git-ref-mutations-to-configured-remote.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/iterations/ITERATION-309-push-git-ref-mutations-to-configured-remote.md) · mirror, do not edit here</sub>
