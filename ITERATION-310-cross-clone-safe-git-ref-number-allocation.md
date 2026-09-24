# ITERATION-310 — Cross-clone-safe git-ref number allocation

🟢 `complete` · [[iteration|Iterations]] · 2026-07-17 · agent · edited 2026-07-17

> **Implements** [[STORY-218|STORY-218-git-ref-stores-are-live-by-default]] Git-ref stores are live by default 🟢

## Objective

Git-ref doc numbers safe across clones — collision detected, never silent duplicate.

## Satisfies

[[STORY-218|STORY-218-git-ref-stores-are-live-by-default]] AC3. ([[AUDIT-019|AUDIT-019-git-ref-store-liveness-remote-by-default-2026-07-17]] F3)

## Context

- Depends: push-on-mutation iteration
- Local-only allocation: `next_number_from_refs` (`src/engine/git_ref_store.rs:61-77`)
- Pattern to copy: reservation push-retry (`src/engine/reservation.rs:214-266` — push claims ref, rejected push → retry next number)
- `reserved_number` hardcoded `None` at all construction sites

## Tasks

1. `create`: push-retry loop — allocate from local refs, push new ref w/ lease (expect absent), rejection → fetch + retry next number (bounded retries).
2. Fallback when remote unreachable: local allocation + warning (consistent w/ push-on-mutation offline semantics).
3. Fake-client tests: collision → retry → next number; bounded retry exhaustion error. `cargo test`.

## Out of scope

Reservation-system unification for filesystem stores.

## Verification

`cargo test`. Fake-client collision test green.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-309|ITERATION-309-push-git-ref-mutations-to-configured-remote]] Push git-ref mutations to configured remote

**Implements**

- 🟢 [[STORY-218|STORY-218-git-ref-stores-are-live-by-default]] Git-ref stores are live by default

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_309["ITERATION-309 Push git-ref mutations to configured remote"]
  ITERATION_310["ITERATION-310 Cross-clone-safe git-ref number allocation"]
  STORY_218["STORY-218 Git-ref stores are live by default"]
  ITERATION_310 -->|implements| STORY_218
  ITERATION_309 -->|blocks| ITERATION_310
  style ITERATION_310 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-310-cross-clone-safe-git-ref-number-allocation.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/iterations/ITERATION-310-cross-clone-safe-git-ref-number-allocation.md) · mirror, do not edit here</sub>
