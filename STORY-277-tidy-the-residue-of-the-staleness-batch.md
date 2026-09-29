# STORY-277 — Tidy the residue of the staleness batch

🟢 `complete` · [[story|Stories]] · 2026-09-08 · Jack Kaloger · edited 2026-09-08

> **Implements** [[RFC-069|RFC-069-document-trust-and-staleness-signals]] Document trust and staleness signals 🟢

As a maintainer reading the staleness code after the fact, I want the small inconsistencies the batch left behind cleaned up, so that the next person to touch it does not inherit three answers to the same question.

## Acceptance criteria

- Given `MockGitRefClient`, when a test reads its call log, then it goes through `call_log()` and the `calls` field is private. Roughly 40 pre-existing sites across `git_ref_store.rs`, `fetch.rs`, `store.rs`, `pin.rs`, `store_dispatch.rs` and `git_ref.rs` read the field directly.
- Given a `stale` finding on an age-driven document, when it renders, then the message does not claim `0 files` — the drift clause belongs to drift-driven documents.
- Given a test that needs a `TypeDef`, when it constructs one, then it uses `TypeDef::test_fixture` rather than naming every field. Twenty literal sites across fifteen files paid a mechanical edit for one new key; the next `[[types]]` key will charge the same toll.
- Given `run <id>` on `show`, when the human output is asserted, then the assertion goes through `show::run` rather than the private `staleness_line` helper. [[STORY-272|STORY-272-see-how-stale-a-document-is]] AC6 says "when I run `show <id>`" and nothing tests that.
- Given `Days`, when it is defined, then it derives only what is used — `PartialOrd`/`Ord` are speculative, `band_by_age` compares `.0`.
- Given the two `diff_stat` tests in `tests/integration/git_ref_test.rs`, when they set up commits, then they share one `commit_all` helper instead of duplicating the closure.
- Given the `validate` test at `src/cli/validate.rs:196`, when the suite runs, then it prints nothing to stdout or stderr.
- Given `cli_fix_config_test.rs:101`, when it dates a fixture, then it uses a fixed date with `finding = "off"` as the other two sites do, not `Utc::now()`.
- Given `default_aging` and `default_stale` in `src/engine/config.rs`, when nothing outside the module calls them, then they are private.
- Given `StalenessRequest`, when it is built per selection change, then it carries the thresholds and the selected type's driver rather than a clone of the whole `Config`.
- Given two governs roots whose glob lists differ only in how they split on commas or in their order — `["a,b"]` against `["a","b"]`, or `["a","b"]` against `["b","a"]` — when `StalenessCache` keys their drift entries, then they get distinct keys. The key is built with `format!("{from} {}", globs.join(","))`, which collides on the first pair and changes on the second, so a warm memo can hand back another root's drift.
- Given the comment at `src/engine/staleness.rs:571`, when it describes what `cannot_be_stale` is bounded by, then it names `aging` rather than claiming the threshold `compute` bands on. `compute` bands stale on `stale`; the short-circuit uses `aging`. It is conservative only while `aging <= stale`, and nothing validates that ordering — so either assert it or say plainly why it holds.

## Notes

Filed out of the [[RFC-069|RFC-069-document-trust-and-staleness-signals]] batch's comprehensive review ([[STORY-272|STORY-272-see-how-stale-a-document-is]] through [[STORY-275|STORY-275-show-the-staleness-band-where-documents-are-inspected]], [[ITERATION-421|ITERATION-421-configure-the-staleness-bands-and-the-per-type-driver]] through [[ITERATION-429|ITERATION-429-show-the-staleness-band-on-the-tui-detail-surface]]). None of these is blocking and none changes behaviour; they are the residue that only showed at batch scale.

The last two criteria were added mid-batch, out of [[STORY-276|STORY-276-bound-the-cost-of-staleness-on-the-validation-path]]'s review: they are residue from the cache [[STORY-276|STORY-276-bound-the-cost-of-staleness-on-the-validation-path]] landed rather than from the original batch. The glob-key one is the only item in this story that can produce a wrong answer rather than an untidy one.

Deliberately excluded: `engine::ops::update::run` has no production caller and just gained a `git` parameter it forwards as `config: None`. That is a pre-existing dead surface, wider by one argument — its own question, not this story's.

---

## Relations

**Implements**

- 🟢 [[RFC-069|RFC-069-document-trust-and-staleness-signals]] Document trust and staleness signals

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_069["RFC-069 Document trust and staleness signals"]
  STORY_277["STORY-277 Tidy the residue of the staleness batch"]
  STORY_277 -->|implements| RFC_069
  style STORY_277 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-277-tidy-the-residue-of-the-staleness-batch.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/stories/STORY-277-tidy-the-residue-of-the-staleness-batch.md) · mirror, do not edit here</sub>
