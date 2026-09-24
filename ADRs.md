# ADRs

Generated mirror of the documents in this repository at [a3fd605](https://github.com/jkaloger/lazyspec/commit/a3fd60553ae44b2ee57387e0cb922c9a43246b86). Manual edits are overwritten on the next sync.

**🟡 draft**

- 🟡 [[ADR-008|ADR-008-context-model-is-a-multi-parent-dag-not-a-linear-chain]] Context model is a multi-parent DAG, not a linear chain
- 🟡 [[ADR-009|ADR-009-depth-bounded-related-traversal-with-distance-tagging]] Depth-bounded related traversal with distance tagging
- 🟡 [[ADR-025|ADR-025-partial-graphql-responses-are-the-error-model]] Partial GraphQL responses are the error model
- 🟡 [[ADR-026|ADR-026-owner-account-kind-is-a-selected-field-not-a-failed-request]] Owner account kind is a selected field, not a failed request

**🟣 review**

- 🟣 [[ADR-027|ADR-027-pagination-composes-across-types-per-round]] Pagination composes across types per round
- 🟣 [[ADR-028|ADR-028-one-composed-graphql-document-is-the-fetch-read-layer]] One composed GraphQL document is the fetch read layer
- 🟣 [[ADR-029|ADR-029-nested-connections-are-capped-below-github-s-node-budget-and-truncation-warns]] Nested connections are capped below GitHub's node budget, and truncation warns
- 🟣 [[ADR-036|ADR-036-structural-create-gate-supersedes-adr-033]] Structural create gate supersedes ADR-033

**🟢 accepted**

- 🟢 [[ADR-001|ADR-001-single-binary-architecture]] Single Binary Architecture
- 🟢 [[ADR-003|ADR-003-typed-relationships]] Typed Relationships Over Directory Nesting
- 🟢 [[ADR-004|ADR-004-flat-navigation-over-panel-focus]] Flat navigation over panel focus
- 🟢 [[ADR-005|ADR-005-git-status-caching-strategy]] Git Status Caching Strategy
- 🟢 [[ADR-006|ADR-006-provenance-as-frontmatter-list-not-document-type]] Provenance as frontmatter list of free-form strings
- 🟢 [[ADR-007|ADR-007-inverse-relationship-keywords-are-write-time-aliases]] Inverse relationship keywords are write-time aliases
- 🟢 [[ADR-010|ADR-010-relationship-types-as-validated-string-newtype-with-config-registry]] Relationship types as validated string newtype with config registry
- 🟢 [[ADR-011|ADR-011-strict-config-load-with-no-engine-baked-defaults]] Strict config load with no engine-baked defaults
- 🟢 [[ADR-012|ADR-012-config-migration-via-fix-config-with-lenient-read]] Config migration via fix --config with lenient read
- 🟢 [[ADR-013|ADR-013-body-content-available-for-fuzzy-match-via-lazy-streaming-index]] Body content available for fuzzy match via lazy streaming index
- 🟢 [[ADR-019|ADR-019-binary-owns-data-skill-owns-prose]] Binary owns data, skill owns prose
- 🟢 [[ADR-020|ADR-020-authorship-is-a-ceiling-on-ai-autonomy]] Authorship is a ceiling on AI autonomy
- 🟢 [[ADR-021|ADR-021-per-type-inline-status-dags]] Per-type inline status DAGs
- 🟢 [[ADR-023|ADR-023-status-as-validated-newtype-over-a-per-type-dag]] Status as validated newtype over a per-type DAG
- 🟢 [[ADR-024|ADR-024-tag-sync-belongs-to-the-documentstore-trait-not-a-cli-special-case]] Tag sync belongs to the DocumentStore trait, not a CLI special-case
- 🟢 [[ADR-030|ADR-030-document-dag-as-a-single-edge-table]] Document DAG as a single edge table
- 🟢 [[ADR-031|ADR-031-wildcard-edge-endpoints-with-specific-over-wildcard-resolution]] Wildcard edge endpoints with specific-over-wildcard resolution
- 🟢 [[ADR-032|ADR-032-edge-migration-by-translating-rewrite-in-fix-config]] Edge migration by translating rewrite in fix --config
- 🟢 [[ADR-033|ADR-033-status-conditioned-create-gating-is-abandoned-not-relocated]] Status-conditioned create gating is abandoned, not relocated
- 🟢 [[ADR-034|ADR-034-an-edge-is-asked-with-the-declaring-document-s-type-as-from]] An edge is asked with the declaring document's type as from
- 🟢 [[ADR-035|ADR-035-a-traversal-row-suppresses-the-relationship-s-global-marker-for-both-roles]] A traversal row suppresses the relationship's global marker for both roles
- 🟢 [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]] Remove web view, Tauri app, and agent subsystem

**⚫ superseded**

- ⚫ [[ADR-002|ADR-002-frontmatter-only-indexing]] ~~Frontmatter-Only Indexing~~
- ⚫ [[ADR-014|ADR-014-agentrunner-trait-as-subprocess-seam-with-claude-p-as-sole-v1-impl]] ~~AgentRunner trait as subprocess seam with claude -p as sole v1 impl~~
- ⚫ [[ADR-015|ADR-015-agent-prompts-are-user-authored-templates-with-zero-engine-defaults]] ~~Agent prompts are user-authored templates with zero engine defaults~~
- ⚫ [[ADR-016|ADR-016-per-type-opt-in-for-agent-mode-off-by-default]] ~~Per-type opt-in for agent mode, off by default~~
- ⚫ [[ADR-017|ADR-017-two-run-modes-on-the-agent-runtime-seam-interactive-via-tui-terminal-handover]] ~~Interactive run mode via a configurable shell command and TUI terminal handover~~
- ⚫ [[ADR-018|ADR-018-multi-document-agent-dispatch-is-single-launch-over-a-documents-render-scope-not-fan-out]] ~~Multi-document agent dispatch is single-launch over a documents render scope, not fan-out~~
- ⚫ [[ADR-022|ADR-022-status-conditioned-gates-instead-of-a-phase-axis]] ~~Status-conditioned gates instead of a phase axis~~
