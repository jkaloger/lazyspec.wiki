# ITERATION-398 — Derive type boundaries in /lazy from the edge table

🟢 `complete` · [[iteration|Iterations]] · 2026-09-01 · Jack Kaloger · edited 2026-09-03

> **Implements** [[STORY-262|STORY-262-derive-agent-type-boundaries-from-the-edge-table]] Derive agent type boundaries from the edge table 🟢
>
> **Blocks** [[ITERATION-399|ITERATION-399-retire-the-union-instruction-from-the-standing-skill-rules]] Retire the union instruction from the standing skill rules 🟢
>
> **Blocks** [[ITERATION-400|ITERATION-400-describe-parent-type-as-containment-not-linkage]] Describe parent_type as containment, not linkage 🟢
>
> **Blocks** [[ITERATION-401|ITERATION-401-report-every-permitted-target-type-at-a-boundary]] Report every permitted target type at a boundary 🟢
>
> **Blocks** [[ITERATION-402|ITERATION-402-report-the-unsatisfied-edge-not-a-gate-that-no-longer-exists]] Report the unsatisfied edge, not a gate that no longer exists 🟢

## Objective

`/lazy`'s prose derives type boundaries from `config --json`'s `edges` and nothing else: the union-of-two-sources instruction, and every sentence that reads boundaries out of `rules` or `parent_type`, is gone.

## Satisfies

[[STORY-262|STORY-262-derive-agent-type-boundaries-from-the-edge-table]] AC1. AC2 lands in [[ITERATION-399|ITERATION-399-retire-the-union-instruction-from-the-standing-skill-rules]], AC3 in [[ITERATION-400|ITERATION-400-describe-parent-type-as-containment-not-linkage]], AC4 in [[ITERATION-401|ITERATION-401-report-every-permitted-target-type-at-a-boundary]], AC5 in [[ITERATION-402|ITERATION-402-report-the-unsatisfied-edge-not-a-gate-that-no-longer-exists]].

## Context

- Story + ACs: [[STORY-262|STORY-262-derive-agent-type-boundaries-from-the-edge-table]], and §Notes: the prose should describe traversal as it actually behaves once edges own it
- What an edge row is and what each position means: [[ADR-030|ADR-030-document-dag-as-a-single-edge-table]] §Decision; [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] §"Interface sketch"
- `"*"` on any position, and specific-over-wildcard: [[ADR-031|ADR-031-wildcard-edge-endpoints-with-specific-over-wildcard-resolution]] §Decision
- That an edge is never a refusal, only a finding: [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] §Design, final bullet
- Touch:
  - `skills/lazy/SKILL.md:79` -- the HARD-GATE paragraph that defines a type-boundary edge as "EITHER via `parent_type` OR via a parent-child `rule` ... Derive boundaries from the UNION". This is the sentence the story is named after
  - `skills/lazy/SKILL.md:90` -- the `<NEVER>` line repeating the union
  - `skills/lazy/SKILL.md:117` -- Preflight step 1, which tells the agent to read `types`, `relationships` and `rules` from `config --json`
  - `skills/lazy/SKILL.md:128` -- the bug-triage step, which says the fix-doc type "may carry a `parent_type` or a `relation-existence` rule (e.g. `iterations-need-stories`)"
  - `skills/lazy/SKILL.md:137` -- "No `parent_type` chain is hardcoded here"
  - `skills/lazy/SKILL.md:155` -- Stop-at-Type-Boundary, "(a `parent_type` edge OR a parent-child `rule`, per the HARD-GATE union)"
  - `skills/lazy/SKILL.md:67` -- the d2 diagram's edge label, `"next step crosses a type boundary (parent_type or parent-child rule), or only work remains"`
  - `src/engine/skills.rs:9-42` -- `EMBEDDED_SKILLS`, which `include_str!`s each `SKILL.md` into the binary; `src/cli/skills.rs:80-97` -- the AGENTS.md writer
  - `src/engine/prompt.rs:177-190` `child_types_for` -- the engine's own answer to the same question, rebuilt off the edge table in [[ITERATION-373|ITERATION-373-walk-the-chain-from-the-edge-table]] Task 5. The prose and this function must agree
- **The direction is the trap.** An edge reads child-to-parent: `from = "iteration"`, `to = ["story"]`, `via = "implements"` says an iteration implements a story. So the *child types of a story* are the `from` values of rows whose `to` admits `story` -- a reverse lookup, not a forward one. The union instruction it replaces read forward (`rule.parent == doc_type` yields `rule.child`), so an agent transliterating the old sentence into the new table gets the arrow backwards and reports the parent type as the thing to create. Write the reverse lookup out as a jq the agent can run, and say which end of it is the boundary being crossed.
- **`"*"` makes "which types are children of this one" unanswerable by lookup alone.** A row with `from = "*"` admits every declared type as a child, so the answer is `types[]` filtered by the row, not a list read off the row. The prose must send the agent to `types` for the vocabulary and to `edges` for the constraint, and must not imply that a boundary's target set is always spelled out on the row.
- **AGENTS.md and `skills/lazy/SKILL.md` have diverged, in both directions.** AGENTS.md is a generated artifact (`src/cli/skills.rs:95` writes it by concatenating the embedded skills), but the checked-in copy carries a `## Rules` section, a "Confirm the plan before mutating" checklist and a longer RED-FLAGS list that `skills/lazy/SKILL.md` does not have -- and its `<BODY-CONTENT>` block mentions `--body-file`, which the skill's does not. The union instruction appears **three** times in AGENTS.md (`:812`-adjacent HARD-GATE, the `<NEVER>` line, and the `## Rules` bullet at `:923`) and twice in the skill. **Decide, and record it:** either back-port AGENTS.md's extra prose into `skills/lazy/SKILL.md` and regenerate, or edit both files by hand and accept that the generator's output no longer matches the checked-in file. Regenerating without back-porting silently deletes prose. This decision governs the four slices after this one, so it belongs here and not in each of them.
- **`rules` will not exist to read.** [[ITERATION-385|ITERATION-385-delete-validationrule]] removes `Config.rules`, so `config --json` stops carrying the key entirely -- the instruction at `:117` does not merely become redundant, it names a field that is absent. That is the blocking edge to 385. [[ITERATION-373|ITERATION-373-walk-the-chain-from-the-edge-table]] and [[ITERATION-374|ITERATION-374-walk-the-related-neighbourhood-from-the-edge-table]] are the other two: the prose describes traversal, and until those land it would be describing `RelationshipDef.traversal`.

## Tasks

1. Resolve the AGENTS.md divergence from Context first, and write the answer into `skills/README.md` so the next slice does not re-litigate it. Everything after this depends on knowing which file is edited and which is generated.
2. Rewrite `skills/lazy/SKILL.md:79`'s HARD-GATE paragraph: a type-boundary edge is a row in `edges` whose `from` admits the current type and whose `to` admits a different one, with the reverse-lookup direction from Context stated explicitly and `"*"` on either end called out.
3. Give Preflight step 1 (`:117`) the exact command whose output the agent reads -- `lazyspec config --json` -- and name the keys: `types` for the vocabulary and ceilings, `edges` for the DAG, `relationships` for the link verb. Drop `rules`.
4. Rewrite `:90`, `:128`, `:137` and `:155` to the same vocabulary. `:128`'s "`relation-existence` rule (e.g. `iterations-need-stories`)" becomes the edge of that name; the example survives the change because [[ITERATION-383|ITERATION-383-scaffold-a-new-project-with-an-edge-table]] scaffolds a row with that exact name.
5. Update the d2 diagram label at `:67`. A diagram that still says "parent-child rule" is the copy a reader trusts, because it is the one they look at first.
6. Regenerate AGENTS.md through `lazyspec skills install --runtime agents-md` if Task 1 chose regeneration. The skills are `include_str!`d (`src/engine/skills.rs:9-42`), so `cargo build` must run before the install ships the edit -- an install from a stale binary writes the old prose and looks like the edit did not take.
7. Add or extend a test asserting the shipped router prose no longer contains `UNION` or `parent-child rule`. `src/cli/skills.rs` already has a test module; a grep-style assertion over `EMBEDDED_SKILLS` is what makes AC1 verifiable rather than reviewable.

## Out of scope

- The standing `<NEVER>` line in the other six skills (AC2) -> [[ITERATION-399|ITERATION-399-retire-the-union-instruction-from-the-standing-skill-rules]]. This slice fixes `/lazy`'s copy of it and leaves six identical copies standing, which is deliberate: they are one edit applied six times and belong in one sweep.
- Describing `parent_type` (AC3) -> [[ITERATION-400|ITERATION-400-describe-parent-type-as-containment-not-linkage]]. This slice removes `parent_type` from the *boundary* sentences; what it positively means is the next slice's sentence to write.
- Naming every permitted target type in the boundary report (AC4) -> [[ITERATION-401|ITERATION-401-report-every-permitted-target-type-at-a-boundary]]. The report template at `:157-159` still says `<child-type>`, singular.
- The gate prose (AC5) -> [[ITERATION-402|ITERATION-402-report-the-unsatisfied-edge-not-a-gate-that-no-longer-exists]]. `:80` and `:157` still say "even when a `require_parent_status` gate is already satisfied", naming a field [[ITERATION-381|ITERATION-381-retire-the-create-gate-and-the-command-that-sets-it]] deleted.
- Any change to the routing behaviour itself -- what `/lazy` dispatches, when it stops, the authorship ceiling rules. Only the source of the boundary changes.
- `src/engine/prompt.rs`'s `child_types_for` -> [[ITERATION-373|ITERATION-373-walk-the-chain-from-the-edge-table]]. This slice makes the prose agree with it; it does not touch it.

## Principles / conventions

`lazyspec convention` and the dictums it lists. Dictum 2: the prose's job is to name the command and the key an agent reads, not to describe the DAG in words. `writing-skills` governs the edit: an instruction is verifiable when it names a command and a field, and unverifiable when it names a concept.

## Verification

`grep -n 'UNION\|parent-child rule' skills/lazy/SKILL.md AGENTS.md` finds nothing. `cargo build && lazyspec skills install --runtime claude` into a scratch project, then read `.claude/skills/lazy/SKILL.md`: its boundary paragraph names `edges` and the jq in it, run against this repo's `config --json`, returns the rows that name `iteration` on either end.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-373|ITERATION-373-walk-the-chain-from-the-edge-table]] Walk the chain from the edge table
- 🟢 [[ITERATION-374|ITERATION-374-walk-the-related-neighbourhood-from-the-edge-table]] Walk the related neighbourhood from the edge table
- 🟢 [[ITERATION-385|ITERATION-385-delete-validationrule]] Delete ValidationRule

**Blocks**

- 🟢 [[ITERATION-399|ITERATION-399-retire-the-union-instruction-from-the-standing-skill-rules]] Retire the union instruction from the standing skill rules
- 🟢 [[ITERATION-400|ITERATION-400-describe-parent-type-as-containment-not-linkage]] Describe parent_type as containment, not linkage
- 🟢 [[ITERATION-401|ITERATION-401-report-every-permitted-target-type-at-a-boundary]] Report every permitted target type at a boundary
- 🟢 [[ITERATION-402|ITERATION-402-report-the-unsatisfied-edge-not-a-gate-that-no-longer-exists]] Report the unsatisfied edge, not a gate that no longer exists

**Implements**

- 🟢 [[STORY-262|STORY-262-derive-agent-type-boundaries-from-the-edge-table]] Derive agent type boundaries from the edge table

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_373["ITERATION-373 Walk the chain from the edge table"]
  ITERATION_374["ITERATION-374 Walk the related neighbourhood from the edge table"]
  ITERATION_385["ITERATION-385 Delete ValidationRule"]
  ITERATION_398["ITERATION-398 Derive type boundaries in /lazy from the edge table"]
  ITERATION_399["ITERATION-399 Retire the union instruction from the standing skill rules"]
  ITERATION_400["ITERATION-400 Describe parent_type as containment, not linkage"]
  ITERATION_401["ITERATION-401 Report every permitted target type at a boundary"]
  ITERATION_402["ITERATION-402 Report the unsatisfied edge, not a gate that no longer exists"]
  STORY_262["STORY-262 Derive agent type boundaries from the edge table"]
  ITERATION_398 -->|implements| STORY_262
  ITERATION_398 -->|blocks| ITERATION_399
  ITERATION_398 -->|blocks| ITERATION_400
  ITERATION_398 -->|blocks| ITERATION_401
  ITERATION_398 -->|blocks| ITERATION_402
  ITERATION_373 -->|blocks| ITERATION_398
  ITERATION_374 -->|blocks| ITERATION_398
  ITERATION_385 -->|blocks| ITERATION_398
  style ITERATION_398 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-398-derive-type-boundaries-in-lazy-from-the-edge-table.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/iterations/ITERATION-398-derive-type-boundaries-in-lazy-from-the-edge-table.md) · mirror, do not edit here</sub>
