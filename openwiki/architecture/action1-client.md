---
type: Architecture
title: Action1 REST client, auth, retry and errors
description: "How Action1Client talks to the Action1 API - OAuth2 token provider, method-aware retry rules, path and URL safety, redirect refusal, timeouts and cancellation, pagination walker, and error-to-hint mapping."
tags: [client, oauth2, retry, http, upstream]
openwiki:
  roles: [architecture, integration]
  change_kinds: [lifecycle, security, upstream-api]
  source_paths: [src/client/action1Client.ts, src/client/auth.ts, src/client/retry.ts, src/client/errors.ts, src/client/pagination.ts, src/client/endpointInfo.ts]
  symbols: [Action1Client, RequestOptions, TokenProvider, withRetry, shouldRetry, assertSafeApiPath, Action1ApiError, Action1AuthError, Action1TimeoutError, deriveHint, paginate, parsePageEnvelope, fetchEndpointInfo]
  test_paths: [tests/unit/action1Client.test.ts, tests/unit/action1Client401Retry.test.ts, tests/unit/clientReliability.test.ts, tests/unit/auth.test.ts, tests/unit/retry.test.ts, tests/unit/pagination.test.ts, tests/unit/errorsHint.test.ts, tests/security/redirect.test.ts, tests/security/errorRedaction.test.ts]
  invariants: ["A non-GET/HEAD request is never retried after it may have reached Action1 (only 429 and pre-send network errors).", "Redirects are never followed (redirect: error).", "The resolved URL must keep the ACTION1_BASE_URL origin and base path.", "Token cache is either fully updated or untouched."]
  validation_commands: ["bunx vitest run tests/unit/action1Client.test.ts tests/unit/clientReliability.test.ts tests/unit/auth.test.ts tests/security/redirect.test.ts --reporter=dot"]
verified:
  - by: openwiki/0.7.2
    at: 2026-11-30T08:07:29.008Z
sources:
  - id: openwiki-source-1bed0292ee828a19c8d44595
    resource: repo://src/client/action1Client.ts
  - id: openwiki-source-0087b1041f7164c7f30b3399
    resource: repo://src/client/auth.ts
  - id: openwiki-source-b3342dbe1e064519cc96a352
    resource: repo://src/client/endpointInfo.ts
  - id: openwiki-source-01020f00343f53e47a3efd4c
    resource: repo://src/client/errors.ts
  - id: openwiki-source-75569c81ce4e884f75adc3b1
    resource: repo://src/client/pagination.ts
  - id: openwiki-source-2439814640a450f8dbc01cd3
    resource: repo://src/client/retry.ts
  - id: openwiki-source-98396f2fbf8466b8b1bcb0a1
    resource: repo://src/http.ts
  - id: openwiki-source-c23b37f990e16d1487b7004b
    resource: repo://src/tools/generated/runtime.ts
  - id: openwiki-source-adc81634e4263a8cf1b656f5
    resource: repo://src/tools/groups.ts
  - id: openwiki-source-431e7862365c20ef4dc94c0f
    resource: repo://src/tools/helpers.ts
  - id: openwiki-source-92cfd97f220c8f63785e2cac
    resource: repo://src/tools/raw.ts
  - id: openwiki-source-921ee6d6cbca27cd392ff6ff
    resource: repo://src/tools/startAction.ts
  - id: openwiki-source-5830f3604ed0232f1d8757ca
    resource: repo://tests/security/redirect.test.ts
  - id: openwiki-source-4d594835f977ed37b7159030
    resource: repo://tests/unit/action1Client401Retry.test.ts
  - id: openwiki-source-550e5ad8abd30c9ced58570b
    resource: repo://tests/unit/clientReliability.test.ts
generated: { by: "openwiki/0.7.2", at: "2026-11-30T08:07:29.008Z" }
---

# Action1 REST client, auth, retry and errors

`Action1Client` (`src/client/action1Client.ts`) is the only code that talks to `ACTION1_BASE_URL`. One instance is shared by every tool of a server (stdio: one per process; HTTP: one shared across per-request servers, see [Runtime and transports](runtime-and-transports.md)). It holds no per-request state; per-call state comes from the `AsyncLocalStorage` request context.

## Request pipeline

```mermaid
flowchart TD
  A["request(path, opts)"] --> B["buildUrl: assertSafeApiPath and origin and base-path pin"]
  B --> C["AbortSignal.any over caller signal, MCP request signal and timeout"]
  C --> D["withRetry(doRequest)"]
  D --> E["tokens.getAccessToken, abortable"]
  E --> F{"approved mutation?"}
  F -- yes --> G["noteExecutionSent: destructive_executed audit once, before first send"]
  F -- no --> H["fetch with redirect error"]
  G --> H
  H --> I{"response status"}
  I -- "401" --> J["invalidate token and retry once, any method"]
  I -- "not ok" --> K["Action1ApiError with hint and retryAfterMs"]
  I -- "204" --> L["undefined"]
  I -- "JSON" --> M["parsed body"]
  I -- "text" --> N["text, CSV and JSON masked when ACTION1_REDACT_PII is on"]
```

*Caption: one call, including token wait, every attempt and back-off sleeps, shares one `ACTION1_REQUEST_TIMEOUT_MS` budget and the caller signals.*

### Invariants worth knowing

- **Path safety**: `assertSafeApiPath` (exported from `src/client/action1Client.ts`) rejects empty segments, dot segments (also `%2e`), segments decoding to `/` or `\`, raw backslashes, control characters and malformed percent-encoding. `buildUrl` uses the single-argument `new URL(base + path)` form on purpose (the two-argument form lets `//evil` override the host) and re-checks origin and base path. Tools call `assertSafeApiPath` *before* the destructive guard (`runGenerated` in `src/tools/generated/runtime.ts` and the raw tool in `src/tools/raw.ts`), so a dry-run preview never shows a path the client would refuse.
- **Retry policy** (`shouldRetry`): 429 always; status 0 (wrapped network error) retries transient errors for GET/HEAD but only *pre-send* errors for other methods; 5xx only for GET/HEAD. `RequestOptions.retry: false` disables retries and is used by mutations that must not run twice (for example `startAction` and the group-membership tools in `src/tools/groups.ts`). `withRetry` uses exponential back-off (base 250 ms, max 4 s, 5 attempts) with ±25 % jitter; server `Retry-After` is honoured verbatim, capped at 60 s (`RETRY_AFTER_CEILING_MS`).
- **401 handling**: the token is invalidated and the request is re-issued once inside `doRequest`, for every method. This happens independently of the `retry` option, so `retry: false` still allows this single re-send. A second 401 surfaces as `Action1ApiError`. A 401 means the request was rejected before processing, which is why re-issuing it is safe.
- **Timeouts**: `Action1TimeoutError` for the budget; caller cancellation surfaces as `AbortError`. Mutation timeouts say the request "may already have been processed".
- **Text bodies**: non-JSON answers (CSV exports) pass `redactPiiInBody` when PII masking is on, because key-based masking in `jsonResult` cannot see them.

## Retry matrix

| Failure | GET / HEAD | POST, PUT, PATCH, DELETE |
|---|---|---|
| 429 | retried | retried (rejected before processing) |
| 5xx | retried | sent once; error says it was not retried |
| Pre-send network code (`ENOTFOUND`, `EAI_AGAIN`, `ECONNREFUSED`, `UND_ERR_CONNECT_TIMEOUT`) | retried | retried |
| Other transient network code (`ECONNRESET`, `ETIMEDOUT`, `EPIPE`, `UND_ERR_SOCKET`, header or body timeouts) | retried | sent once; error says it was not retried |
| 401 | re-sent once after token invalidation | re-sent once after token invalidation |
| Timeout or caller abort | not retried | not retried |

## `TokenProvider` (`src/client/auth.ts`)

OAuth2 `client_credentials`, refresh-token renewal with fallback, renewal five minutes before expiry (`REFRESH_LEAD_MS`), concurrent callers share one in-flight promise, and transient token failures (network error, token timeout, HTTP 429 or 5xx) are retried within a bounded schedule of three attempts in total (`TOKEN_RETRY`); credential errors are not retried. Token requests refuse redirects so the secret only goes to `ACTION1_BASE_URL`. `state()` (`cached` | `failing` | `not_acquired`) feeds `/readyz` without any network call. Contract: `cache` is either fully updated or untouched; `abortable()` lets one caller stop waiting without cancelling the shared fetch.

## Errors (`src/client/errors.ts`)

`Action1ApiError` (HTTP status; status 0 = network or refused redirect), `Action1AuthError`, `Action1TimeoutError`. `deriveHint(status, url, method)` produces actionable guidance (for example 403 hints that name the missing role permission such as `view_vulnerabilities` or `view_audit`), and `toToolErrorText()` is what `runTool` in `src/tools/helpers.ts` returns to the model. Bodies and paths are redacted before they reach text or logs (`redactPath`, [Redaction and audit](../security/redaction-and-audit.md)).

## Pagination and endpoint lookup

- `client.paginate()` / `paginate()` walk `limit`/`from` lists and stop on `pageHasMore`, `maxItems` or abort; `parsePageEnvelope` tolerates the envelope variants Action1 uses (bare array, `items`, next-page links). Tool-level cursors are a different layer: see [Output shaping and pagination](../domain/output-and-pagination.md).
- `fetchEndpointInfo` reads the canonical `GET /endpoints/managed/{org}/{id}` and falls back to scanning the list on 403/404 (the `/general` suffix in `self` URLs is a UI artifact that returns 403).

## Change guidance

- Add a client option -> `RequestOptions` + `doRequest`; keep audit-before-first-send and the retry matrix; add a case to `tests/unit/clientReliability.test.ts`.
- Anything that sends credentials must pass `redirect: "error"`; `tests/security/redirect.test.ts` scans every `fetch(` call under `src/` and `scripts/` (except the credential-free spec download), including `scripts/live-shape-check.mjs`.
- Calling a path not in the vendored spec requires an entry in `src/codegen/spec/known-undocumented-endpoints.json` (see [Codegen and spec](../workflows/codegen-and-spec.md)).
- Narrow check: the command in front matter; broader `bun run test:security` only when redaction or redirect behaviour changed.
