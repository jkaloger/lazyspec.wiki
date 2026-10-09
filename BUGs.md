# BUGs

Generated mirror of the documents in this repository at [7b2e5ae](https://github.com/jkaloger/lazyspec/commit/7b2e5aefa606dfdc8cabcaad7c42df392818436b). Manual edits are overwritten on the next sync.

**⚪ reported**

- ⚪ [[BUG-012|BUG-012-clickup-task-type-filter-only-accepts-numeric-id-not-name]] ClickUp task type filter only accepts numeric id, not name
- ⚪ [[BUG-014|BUG-014-ordinary-relation-link-fails-on-github-issue-without-lazyspec-body-comment]] ordinary relation link fails on github issue without lazyspec body comment
- ⚪ [[BUG-017|BUG-017-fix-config-injects-a-generic-lifecycle-onto-store-backed-types]] fix --config injects a generic lifecycle onto store-backed types
- ⚪ [[BUG-018|BUG-018-loader-accepts-a-parent-type-naming-no-declared-type]] Loader accepts a parent_type naming no declared type
- ⚪ [[BUG-019|BUG-019-split-gitrefops-fifteen-methods-one-used-per-consumer]] Split GitRefOps: fifteen methods, one used per consumer
- ⚪ [[BUG-020|BUG-020-pin-re-serialises-frontmatter-and-churns-quoting]] pin re-serialises frontmatter and churns quoting
- ⚪ [[BUG-021|BUG-021-pin-stamps-reviewed-even-when-every-ref-failed-to-pin]] pin stamps reviewed even when every ref failed to pin
- ⚪ [[BUG-022|BUG-022-one-git-subprocess-per-rotted-glob-paid-synchronously-by-the-tui]] One git subprocess per rotted glob, paid synchronously by the TUI
- ⚪ [[BUG-023|BUG-023-batch-cleanup-reflist-naming-unwrap-in-fix-bare-query-glob-match]] Batch cleanup: RefList naming, unwrap in fix, bare-query glob match
- ⚪ [[BUG-024|BUG-024-state-which-repository-a-reviewed-sha-belongs-to]] State which repository a reviewed sha belongs to
- ⚪ [[BUG-025|BUG-025-filters-view-expands-the-wrong-document]] Filters view expands the wrong document
- ⚪ [[BUG-026|BUG-026-shorthand-id-resolution-too-strict-on-case-and-padding]] Shorthand ID resolution too strict on case and padding
- ⚪ [[BUG-028|BUG-028-git-ref-store-races-itself-on-concurrent-writes-and-wedges-the-remote-after-one-missed-push]] git-ref store races itself on concurrent writes and wedges the remote after one missed push
- ⚪ [[BUG-034|BUG-034-subdirectory-children-have-inconsistent-identity-across-resolvers]] Subdirectory children have inconsistent identity across resolvers
- ⚪ [[BUG-035|BUG-035-context-json-emits-target-as-a-path-string-not-a-record]] context --json emits target as a path string, not a record
- ⚪ [[BUG-036|BUG-036-deleting-a-bundle-removes-only-index-md]] Deleting a bundle removes only index.md
- ⚪ [[BUG-037|BUG-037-staleness-cache-written-into-working-tree-without-gitignore]] Staleness cache written into working tree without gitignore
- ⚪ [[BUG-038|BUG-038-rust-symbol-extraction-omits-leading-attributes-and-doc-comments]] Rust symbol extraction omits leading attributes and doc comments
- ⚪ [[BUG-039|BUG-039-editing-a-bundle-part-raises-a-false-push-conflict]] Editing a bundle part raises a false push conflict

**⚪ triaged**

- ⚪ [[BUG-001|BUG-001-opening-editor-from-the-tui-stalls-30s-on-linux]] Opening $EDITOR from the TUI stalls ~30s on Linux
- ⚪ [[BUG-002|BUG-002-create-seeds-status-draft-for-types-whose-lifecycle-lacks-it]] create seeds status draft for types whose lifecycle lacks it
- ⚪ [[BUG-006|BUG-006-push-failure-warnings-stderr-only-json-mutation-output-lacks-unsynced-signal]] Push-failure warnings stderr-only; --json mutation output lacks unsynced signal
- ⚪ [[BUG-007|BUG-007-github-backed-types-with-custom-lifecycles-still-derive-draft-at-birth]] GitHub-backed types with custom lifecycles still derive draft at birth
- ⚪ [[BUG-008|BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle]] GitHub milestones and issues should inherit remote counterpart's status lifecycle
- ⚪ [[BUG-009|BUG-009-tui-doc-table-doesn-t-refresh-on-external-file-change-sidebar-count-updates-but-table-shows-stale-rows]] TUI doc table doesn't refresh on external file change; sidebar count updates but table shows stale rows

**🔵 in-progress**

- 🔵 [[BUG-015|BUG-015-github-issue-body-write-path-silently-drops-concurrent-content-edits]] github issue body write path silently drops concurrent content edits

**⚪ fixed**

- ⚪ [[BUG-003|BUG-003-wrap-mode-measures-unconfigured-tag-provenance-columns-inflating-row-heights]] Wrap mode measures unconfigured tag/provenance columns, inflating row heights
- ⚪ [[BUG-004|BUG-004-show-open-json-prints-human-text-on-ambiguous-id-instead-of-json-error]] show --open --json prints human text on ambiguous ID instead of JSON error
- ⚪ [[BUG-005|BUG-005-cli-show-open-does-not-whitespace-split-viewer-command]] CLI show --open does not whitespace-split viewer command
- ⚪ [[BUG-011|BUG-011-tui-search-blocks-ui-thread-per-keystroke]] TUI search blocks UI thread per keystroke
- ⚪ [[BUG-013|BUG-013-related-to-relations-missing-from-tui-relations-tab]] related-to relations missing from TUI Relations tab
- ⚪ [[BUG-016|BUG-016-update-body-omits-the-frontmatter-separator-newline]] update --body omits the frontmatter separator newline
- ⚪ [[BUG-027|BUG-027-update-assignee-writes-unquoted-yaml-silently-unloading-the-document]] update --assignee writes unquoted YAML, silently unloading the document
- ⚪ [[BUG-029|BUG-029-no-cli-subcommand-writes-governs-update-attr-governs-rejects-it-as-unknown]] No CLI subcommand writes governs; update --attr governs rejects it as unknown
- ⚪ [[BUG-030|BUG-030-tui-freezes-after-startup-poll-cache-rewrite-storm-runs-full-validation-per-watcher-event]] TUI freezes after startup poll: cache rewrite storm runs full validation per watcher event
- ⚪ [[BUG-031|BUG-031-tui-preview-blanks-mid-view-watcher-evictions-delete-the-body-cache-instead-of-marking-it-stale]] TUI preview blanks mid-view: watcher evictions delete the body cache instead of marking it stale
- ⚪ [[BUG-032|BUG-032-git-store-per-type-clones-and-push-on-write-reject-a-second-create]] git store: per-type clones and push-on-write reject a second create
- ⚪ [[BUG-033|BUG-033-clippy-pre-push-hook-compiles-deps-with-the-caller-s-rustc-not-the-flake-s]] clippy pre-push hook compiles deps with the caller's rustc, not the flake's

**🟡 draft**

- 🟡 [[BUG-010|BUG-010-github-issues-create-attaches-redundant-lazyspec-label-when-github-issue-type-set]] GitHub-issues create attaches redundant lazyspec: label when github_issue_type set
