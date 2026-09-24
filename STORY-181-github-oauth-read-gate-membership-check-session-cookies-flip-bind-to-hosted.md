# STORY-181 — GitHub OAuth read gate, membership check, session cookies; flip bind to hosted

🟢 `accepted` · [[story|Stories]] · 2026-06-30 · jkaloger · edited 2026-07-01

> **Implements** [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] ~~Read-only web view for lazyspec docs~~ ⚫

## Context

[[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] gates the hosted view behind GitHub OAuth: a reviewer authenticates with their existing GitHub account and is admitted iff they are a collaborator/member on the configured repo. This story adds the OAuth web-application flow (`GET /auth/github`, `GET /auth/callback`), the membership check, signed-cookie sessions, and the bind policy that ties auth to hosting. It is the last story and gates hosted deployment; [[STORY-176|STORY-176-serve-skeleton-feature-flag-axum-server-arc-store-document-list]] through 180 are developable and demoable on loopback without it.

Two RFC constraints are load-bearing. First, **auth and bind are not independent**: any non-loopback bind requires OAuth configured, and the server refuses to start hosted without it; the no-auth path exists only for `127.0.0.1` single-user local dev. Second, the membership check runs once at session establishment and is cached for a bounded TTL (per-request checks would couple every page load to GitHub latency and rate limits); when the GitHub API is unavailable at establishment, the server **fails closed** (denies the session). Revocation is therefore eventually consistent, bounded by the TTL.

The authoritative admission check is GitHub's collaborator-permission endpoint for the configured repo (`GET /repos/{owner}/{repo}/collaborators/{username}/permission`); a non-error permission of `read` or higher admits. OAuth client id/secret, repo coordinates, and session TTL are configured out-of-band (env / `.lazyspec.toml` `[web]`), never committed. Read scope only.

## Acceptance Criteria

- **Given** a hosted bind (any non-loopback address) and no OAuth configuration
  **When** `lazyspec serve --bind <non-loopback>` is invoked
  **Then** the server refuses to start, exits non-zero, and prints that hosted bind requires OAuth.

- **Given** a loopback bind (`127.0.0.1`)
  **When** `serve` starts without OAuth
  **Then** it runs in single-user no-auth mode (the [[STORY-176|STORY-176-serve-skeleton-feature-flag-axum-server-arc-store-document-list]] behavior is preserved).

- **Given** a hosted, OAuth-configured instance and a request with no valid session cookie
  **When** the client hits any content route
  **Then** it is redirected through `GET /auth/github` into the GitHub web-application OAuth flow (read scope only).

- **Given** the OAuth handshake
  **When** `GET /auth/github` issues the authorize redirect and `GET /auth/callback` receives the response
  **Then** a `state` parameter is generated, stored, and verified on callback; a callback with a missing or mismatched `state` is rejected with HTTP 400 and no session is created.

- **Given** a valid OAuth callback for a user whose collaborator permission on the configured repo is `read` or higher
  **When** `GET /auth/callback` completes
  **Then** a signed session cookie is set and the user is admitted.

- **Given** a valid OAuth callback for a user with no collaborator permission on the repo
  **When** the membership check runs
  **Then** no session cookie is set and the response is HTTP 403.

- **Given** the GitHub API returns an error or is unreachable at session establishment
  **When** the membership check is attempted
  **Then** the server fails closed: no session cookie is set and the response is HTTP 503 (the user is not admitted).

- **Given** a request carrying a session cookie whose signature does not verify
  **When** the request is processed
  **Then** the cookie is rejected (treated as unauthenticated) and the user is sent back through the OAuth flow.

- **Given** an established session and a configured TTL of `T`
  **When** requests arrive within `T` of establishment
  **Then** the cached membership result is used with no GitHub API call; the first request after `T` re-runs the membership check.

## Scope

### In Scope

- `GET /auth/github` and `GET /auth/callback` OAuth web-application flow (read scope), including `state`/CSRF generation and verification.
- Repo collaborator-permission check (`read`-or-higher admits) at session establishment, cached for a bounded, configurable TTL.
- Fail-closed behavior (HTTP 503, no session) when the GitHub API errors or is unreachable; HTTP 403 for authenticated-but-unauthorized users.
- Signed-cookie sessions with signature verification (tampered cookies rejected).
- Bind policy: hosted (non-loopback) requires OAuth; loopback allows no-auth.
- Out-of-band config: OAuth client id/secret, repo coordinates, and `[web] session_ttl` (default 15 minutes), all uncommitted.
- `--bind <addr>` flag wired to the policy.

### Out of Scope

- Write scopes or any write-back (RFC non-goal).
- Per-request membership re-checks (explicitly rejected for latency/rate-limit reasons; TTL-bounded caching only).
- Differentiated in-app permissions: the view is read-only single-tier, so admission is binary (admitted / denied); "permissions mirror the repo" reduces to the admit/deny gate.
- A separate identity system; GitHub accounts are the only identity.
- Org-team membership as a distinct path: admission is by repo collaborator permission, not org-team resolution.
- Multi-repo / multi-project hosting (one instance serves one project).

---

## Relations

**Blocked by**

- 🟢 [[STORY-176|STORY-176-serve-skeleton-feature-flag-axum-server-arc-store-document-list]] serve skeleton: feature flag, axum server, Arc<Store>, document list

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-238|ITERATION-238-gate-hosted-web-view-behind-github-oauth-read-access]] Gate hosted web view behind GitHub OAuth read access

**Implements**

- ⚫ [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] ~~Read-only web view for lazyspec docs~~

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_238["ITERATION-238 Gate hosted web view behind GitHub OAuth read access"]
  RFC_052["RFC-052 Read-only web view for lazyspec docs"]
  STORY_176["STORY-176 serve skeleton: feature flag, axum server, Arc<Store>, document list"]
  STORY_181["STORY-181 GitHub OAuth read gate, membership check, session cookies; flip bind to hosted"]
  STORY_181 -->|implements| RFC_052
  ITERATION_238 -->|implements| STORY_181
  STORY_176 -->|blocks| STORY_181
  style STORY_181 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-181-github-oauth-read-gate-membership-check-session-cookies-flip-bind-to-hosted.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/stories/STORY-181-github-oauth-read-gate-membership-check-session-cookies-flip-bind-to-hosted.md) · mirror, do not edit here</sub>
