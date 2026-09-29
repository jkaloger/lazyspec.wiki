# ADR-026 — Owner account kind is a selected field, not a failed request

🟡 `draft` · [[adr|ADRs]] · 2026-08-06 · Jack Kaloger · edited 2026-08-06

> **Implements** [[RFC-065|RFC-065-single-composed-graphql-request-for-github-fetch]] Single composed GraphQL request for GitHub fetch 🟢

## Context

Resolving a Projects v2 board's field schema needed the owner's account kind,
and the code learned it by guessing: `gh_schema::try_org_then_user` fired an
`organization(login:)`-rooted query and, if the response's node pointer came
back null, fired the `user(login:)`-rooted one. A user-owned repo therefore
paid two requests per board -- one of them known in advance to fail -- and the
discriminator was a failed request rather than a value.

That cost multiplied. `refresh_schema_snapshot` runs once per `github-issues`
type, so a config with ten such types and one authority board issued ten to
twenty board-schema probes per fetch, on both the CLI and the TUI poll.

GraphQL will merge two selections that share an alias when both resolve the
same type. `projectV2(number:)` resolves `ProjectV2` under `Organization` and
under `User` alike, so the same alias may be written into both inline fragments
of one `owner { ... }` selection. Verified against the live API in a single
request.

## Decision

The owner subtree selects `__typename` and carries every authority board as
`b<n>: projectV2(number: n)` inside **both** the `... on Organization` and the
`... on User` fragment, from one shared `fields` selection constant. Whichever
fragment applies answers; the other contributes nothing. The account kind is a
selected field of the response, never something inferred from a request that
failed.

`issueTypes` stays inside the Organization fragment alone, because that is
where GitHub defines it. Its absence on a user-owned repo is an answer -- that
account has no issue types -- not a failure, and so resolves to an empty set
with no warning. Boards differ: their alias is present under either account
kind, so an absent or null `b<n>` is a failure and keeps the board's prior ids
([[ADR-025|ADR-025-partial-graphql-responses-are-the-error-model]]).

`try_org_then_user`, `fetch_project_fields`, `OwnerKind` and the two
`PROJECT_FIELDS_*` query constants are deleted.

## Consequences

Board schemas cost zero additional requests: they ride the round that already
fetches milestones and issue types, whatever the number of boards or types.

Issue types are now keyed on `repository.owner.issueTypes` rather than on
`repository.owner`, so an `errors[]` entry naming one board no longer condemns
its sibling selections.

A bare-owner node-id lookup (`resolve_project_id_live`, `resolve_owner_node_id`)
still probes org-then-user. The round is rooted at a repository and cannot
answer for an owner login alone, so that probe moved into `store_dispatch` as a
private helper rather than being removed.

---

## Relations

**Implements**

- 🟢 [[RFC-065|RFC-065-single-composed-graphql-request-for-github-fetch]] Single composed GraphQL request for GitHub fetch

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_026["ADR-026 Owner account kind is a selected field, not a failed request"]
  RFC_065["RFC-065 Single composed GraphQL request for GitHub fetch"]
  ADR_026 -->|implements| RFC_065
  style ADR_026 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-026-owner-account-kind-is-a-selected-field-not-a-failed-request.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/adrs/ADR-026-owner-account-kind-is-a-selected-field-not-a-failed-request.md) · mirror, do not edit here</sub>
