# ITERATION-268 — ClickUp API client + reqwest transport + token validation

🟢 `complete` · [[iteration|Iterations]] · 2026-07-05 · unknown · edited 2026-07-10

> **Implements** [[STORY-197|STORY-197-connect-lazyspec-to-a-clickup-account]] Connect lazyspec to a ClickUp account 🟢
>
> **Blocks** [[ITERATION-269|ITERATION-269-setup-clickup-command-global-credential-file]] setup clickup command + global credential file 🟢

## Objective

Introduce lazyspec's first native reqwest HTTP client behind a `ClickupClient` trait whose token-validation call hits ClickUp's `/user` endpoint.

## Context

- Story + ACs: [[STORY-197|STORY-197-connect-lazyspec-to-a-clickup-account]] (auth). This slice delivers the transport + validation half; the credential file + `setup` command are a separate iteration.
- Design: [[RFC-056|RFC-056-clickup-store]] §Transport, §Auth, and Interfaces (`ClickupClient` trait). Follow the reqwest-error-variant + HTTP-status classification posture; do NOT copy gh.rs `classify_gh_error`/`extract_http_status` stderr-substring scraping ([[RFC-056|RFC-056-clickup-store]] names the x509->"HTTP 509" misparse).
- Mirror the existing `GhCli`/fake split for the real-impl + fake-impl pattern.
- Touch: new client module (e.g. `src/store/clickup/client.rs`), reqwest added to Cargo.toml (see installing-dependencies skill), a fake `ClickupClient` for tests.

## Satisfies

[[STORY-197|STORY-197-connect-lazyspec-to-a-clickup-account]] non-functional (native reqwest transport; error classification by real `reqwest::Error` variants + HTTP status codes) and the `/user`-validation logic underpinning AC1/AC2. File write + global read deferred (next iteration).

## Tasks

1. Add reqwest as a dependency (rustls/native-tls per project norms) via the installing-dependencies skill; no hand-editing lockfiles.
2. Define the `ClickupClient` trait with an `auth_status`/token-validation method taking a token and calling `GET /user`.
3. Implement the reqwest-backed real client against base URL `https://api.clickup.com/api/v2`; token in raw `Authorization` header (no `Bearer` prefix, `pk_`-prefixed personal token). Build a `ClickupError` classified off `reqwest::Error` variants (connect/timeout/decode) and HTTP status (401/403 -> invalid token, 429 -> rate limit, 5xx -> upstream).
4. Rate-limit handling: on 429, parse `X-RateLimit-Reset` (Unix epoch) / `X-RateLimit-Remaining` headers into the `ClickupError::RateLimited` variant carrying the reset instant; the client backs off to that instant rather than spinning. Per-token budget is 100 req/min on Free/Unlimited/Business.
5. Implement a fake `ClickupClient` returning scripted valid/invalid/error responses for downstream tests.
6. Unit-test classification: mapping from status codes and error variants to `ClickupError` cases, including 429 -> `RateLimited` with the reset instant taken from the header.

## Out of scope

- `lazyspec setup clickup` command, the `~/.lazyspec/credentials.toml` file, and the global credential read path -> next iteration.
- `ClickupTasksStore`, `StoreBackend::ClickupTasks`, dispatch registry, field/relation mapping -> later [[RFC-056|RFC-056-clickup-store]] stories.

## Principles/conventions

- installing-dependencies skill for adding reqwest.
- type-driven-design skill: model `ClickupError` as a discriminated enum; avoid stringly-typed error paths.
- Test-first per project convention.

## Verification

- A valid token -> `auth_status` returns Ok with the ClickUp user identity.
- A 401 response -> a distinct invalid-token error variant, never a generic string scrape.
- A 429 response with `X-RateLimit-Reset` -> `RateLimited` variant carrying the parsed reset instant; no fake status invented from unrelated digits.

---

## Relations

**Blocks**

- 🟢 [[ITERATION-269|ITERATION-269-setup-clickup-command-global-credential-file]] setup clickup command + global credential file

**Implements**

- 🟢 [[STORY-197|STORY-197-connect-lazyspec-to-a-clickup-account]] Connect lazyspec to a ClickUp account

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_268["ITERATION-268 ClickUp API client + reqwest transport + token validation"]
  ITERATION_269["ITERATION-269 setup clickup command + global credential file"]
  STORY_197["STORY-197 Connect lazyspec to a ClickUp account"]
  ITERATION_268 -->|implements| STORY_197
  ITERATION_268 -->|blocks| ITERATION_269
  style ITERATION_268 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-268-clickup-api-client-reqwest-transport-token-validation.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/iterations/ITERATION-268-clickup-api-client-reqwest-transport-token-validation.md) · mirror, do not edit here</sub>
