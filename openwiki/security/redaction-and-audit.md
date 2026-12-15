---
type: Security Control
title: Logging, redaction, PII masking and audit trail
description: "How action1-mcp keeps secrets and personal data out of logs, errors, previews and tool results: JSON-line logger on stderr, credential redaction layers, ACTION1_REDACT_PII, CSV formula defence, and the audit events (destructive_executed and related) with their caller correlation."
tags: [security, logging, redaction, pii, audit]
openwiki:
  roles: [architecture, operations]
  change_kinds: [security, observability]
  source_paths: [src/utils/logger.ts, src/utils/pii.ts, src/utils/csv.ts, src/utils/audit.ts, src/utils/requestContext.ts, src/tools/helpers.ts, src/client/errors.ts]
  symbols: [log, redact, redactSecretKeys, redactPreview, redactString, logFatal, redactPii, isPiiKey, redactPiiInBody, redactPiiInCsv, piiRedactionEnabled, sanitizeCsvFormulas, bodyDigest, noteExecutionSent]
  test_paths: [tests/security/redaction.test.ts, tests/security/errorRedaction.test.ts, tests/security/successRedaction.test.ts, tests/security/dryRunRedaction.test.ts, tests/security/pii.test.ts, tests/security/piiSweep.test.ts, tests/security/csvSanitize.test.ts, tests/security/csvSanitizeAdversarial.test.ts, tests/integration/auditTrail.test.ts, tests/unit/logger.test.ts, tests/unit/loggerThrottle.test.ts, tests/unit/loggerFatal.test.ts]
  invariants: ["Audit events (log.audit) are level notice, written regardless of ACTION1_LOG_LEVEL and never throttled.", "Every tool result passes redactSecretKeys; with ACTION1_REDACT_PII it also passes redactPii on both text and structured channels.", "The PII key set is derived from the vendored spec and verified by tests/security/pii.test.ts."]
  validation_commands: ["bunx vitest run tests/security/redaction.test.ts tests/security/pii.test.ts tests/integration/auditTrail.test.ts --reporter=dot"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-15T00:25:14.572Z
sources:
  - id: openwiki-source-1bed0292ee828a19c8d44595
    resource: repo://src/client/action1Client.ts
  - id: openwiki-source-01020f00343f53e47a3efd4c
    resource: repo://src/client/errors.ts
  - id: openwiki-source-98396f2fbf8466b8b1bcb0a1
    resource: repo://src/http.ts
  - id: openwiki-source-d1fbef09192ffbab6eff0bc2
    resource: repo://src/index.ts
  - id: openwiki-source-19a209672808dbc8e8fb9bee
    resource: repo://src/resources/index.ts
  - id: openwiki-source-d9b845a7425932c3767a237e
    resource: repo://src/server.ts
  - id: openwiki-source-7a580268126b0612af1891da
    resource: repo://src/tools/destructiveGuard.ts
  - id: openwiki-source-431e7862365c20ef4dc94c0f
    resource: repo://src/tools/helpers.ts
  - id: openwiki-source-03082e32a7adbf02f0dfa7e2
    resource: repo://src/tools/registry.ts
  - id: openwiki-source-76a2a3a057e0fb193f48a6b3
    resource: repo://src/tools/workflows.ts
  - id: openwiki-source-bc94c57fac060965a19cddcd
    resource: repo://src/tools/wrappers/index.ts
  - id: openwiki-source-a123591e3c2028ab6e2ba57a
    resource: repo://src/utils/audit.ts
  - id: openwiki-source-fdd8ea0ff02a49c1a5f0e28d
    resource: repo://src/utils/csv.ts
  - id: openwiki-source-802ad581431769e819a08862
    resource: repo://src/utils/logger.ts
  - id: openwiki-source-432c118a370716672d7492e8
    resource: repo://src/utils/pii.ts
  - id: openwiki-source-58b1230447380f8d66177c3f
    resource: repo://src/utils/requestContext.ts
  - id: openwiki-source-ef543f3db14bcbedc0118559
    resource: repo://tests/integration/auditTrail.test.ts
  - id: openwiki-source-077a1ae40685362af676a172
    resource: repo://tests/security/csvSanitize.test.ts
  - id: openwiki-source-0fd5e1de2390d63f04dbc9e3
    resource: repo://tests/security/dryRunRedaction.test.ts
  - id: openwiki-source-4e5b99a629372fb145661c4d
    resource: repo://tests/security/errorRedaction.test.ts
  - id: openwiki-source-ca5f8d1f38d54293eccbedf9
    resource: repo://tests/security/pii.test.ts
  - id: openwiki-source-b7474f7e67dbb48e915da24e
    resource: repo://tests/security/piiSweep.test.ts
  - id: openwiki-source-36bac797ec7ca07939870b8c
    resource: repo://tests/security/redaction.test.ts
  - id: openwiki-source-75531ae48edc8dc63afd948e
    resource: repo://tests/security/successRedaction.test.ts
  - id: openwiki-source-13202c4a6224d87b14c58b36
    resource: repo://tests/unit/logger.test.ts
  - id: openwiki-source-44a8d1cb85ff39340beb99a5
    resource: repo://tests/unit/loggerFatal.test.ts
  - id: openwiki-source-21641e2a5538a2e131a20622
    resource: repo://tests/unit/loggerThrottle.test.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-15T00:25:14.572Z" }
---

# Logging, redaction, PII masking and audit trail

Stdout carries MCP only. Everything operational goes to **stderr as one JSON object per line** (`src/utils/logger.ts`). There is deliberately no MCP `logging` capability (`logging/setLevel` is deprecated as of 2026-07-28; see the comment in `buildServer`). Operator-facing description: `docs/SECURITY.md` (sections "Logging and audit events", "Redaction", "Data sent to the LLM provider").

## Layers of protection

| Surface | Mechanism | Where |
|---|---|---|
| Log lines | `redact()`: credential-shaped keys become `[REDACTED]`; free-text patterns (Bearer, `api-key-...`, `sk-...`, bare JWT, URL basic auth, `client_secret=`/`refresh_token=`-style pairs, cookies) are masked in strings; depth cut at 6; binary and circular guards; Error objects keep name, redacted message and redacted stack | `logger.ts`: `REDACT_KEY_PATTERNS`, `REDACT_VALUE_PATTERNS`, `redactString` |
| Log meta size | Serialised `meta` above 8 KiB is replaced by a truncation marker with a 4 KiB prefix | `logger.ts` `truncateMetaIfHuge` |
| Successful tool results and resource reads | `redactSecretKeys()` masks credential-shaped keys at any depth (to 256) without touching other values or strings | `jsonResult` and `upstreamBodyText` in `src/tools/helpers.ts`; resource reads in `src/resources/index.ts` |
| Error text | Upstream bodies are redacted at construction; URLs go through `redactPath` (origin and path only); `toToolErrorText` re-applies redaction and, with ACTION1_REDACT_PII, PII masking | `src/client/errors.ts` |
| Dry-run previews | `redactPreview()` (defined in `logger.ts`, called from `checkDestructiveGuard`): no depth cut-off at 6 (deploy bodies nest deeply); it stops only at depth 256, then returns `[truncated]`. Masks credential keys, and runs free-text patterns over strings such as `script_text` | `src/utils/logger.ts`, used by `src/tools/destructiveGuard.ts` |
| Personal data (opt-in) | `ACTION1_REDACT_PII`: `redactPii()` replaces values of PII-named keys with `[REDACTED:pii]` in tool results (both channels), resource reads, error bodies and text/CSV bodies (`redactPiiInBody` routes JSON to `redactPiiInText` and CSV to `redactPiiInCsv`, which masks columns by header) | `src/utils/pii.ts`, applied in `jsonResult`, `upstreamBodyText`, `Action1Client.request`, resource reads and the report-export wrapper |
| Spreadsheet export | `sanitizeCsvFormulas()` prefixes cells that start (after whitespace) with `= + - @ TAB CR` formula triggers; plain negative numbers and phone numbers pass | `src/utils/csv.ts`, used by the `action1_report_export` wrapper |

Two rules govern the layers. Credential-shaped keys are masked on every output channel regardless of configuration. Personal data is masked only when `ACTION1_REDACT_PII` is on, and it is applied to both the text and the structured channel of a tool result.

PII key rules (`isPiiKey`): user/login/logged-on user, user names, e-mail, address and `*_ip`, IPv4/6, MAC, serial, phone, first/last/full name, plus case-sensitive `AD_*` fields; keys are normalised so report display names ("User Name", "IP Address") match. `tests/security/pii.test.ts` derives every personal-data property from the vendored OpenAPI spec and fails when one is not masked, so a spec refresh can surface new keys ([Codegen and spec](../workflows/codegen-and-spec.md)). Known gaps (columns like `Last User`, quoted CSV headers with commas, depth 32 vs 256) are in the quickstart [Backlog](../quickstart.md#backlog).

## Logger behaviour

- Levels follow syslog names; `warn` and `warning` share a rank, and `error`, `critical`, `alert` and `emergency` rank above them. `ACTION1_LOG_LEVEL` is read once at import (see [Configuration](../architecture/configuration.md)). An unknown level passed to `setLogLevel` is logged as `unknown_log_level` at warn and otherwise ignored.
- Throttle: only debug and info entries are counted. Beyond 1 000 entries per minute they are sampled to about 10 %, and one `logger_throttled` notice summarises the dropped count per sample window. Notice and above (audit events, warnings, errors) are never dropped.
- `logFatal(msg, err)` writes a `critical` line that bypasses the level filter and the throttle. The entry point uses it for `uncaught_exception`, `unhandled_rejection` and start-up `fatal` failures, so every death path writes a parseable JSON line first.
- Each line carries `request_id` when it is written inside a tool call or resource read (`RequestContext`, [Runtime and transports](../architecture/runtime-and-transports.md)). Lines written outside a request carry no `request_id`.
- The throttle reset helper is test-only: it throws unless `NODE_ENV=test` or `VITEST=true`.

## Audit events

Audit events are written through `log.audit`, which emits at level notice and bypasses both the level filter and the throttle. Other events are ordinary log lines and follow `ACTION1_LOG_LEVEL`.

| Event | Written by | Level / guarantees |
|---|---|---|
| `tool_call` | `timedCall` in `src/tools/registry.ts`, once per `tools/call` | info, or warn when the outcome is `error`; fields: `tool`, `duration_ms`, `outcome` (`ok`, `error`, `dry_run`, `refused`), `upstream_status`, `attempts`, `org`, `caller`, and `error` (first 300 characters) on failure. Not an audit event: subject to the throttle and the level filter |
| `destructive_dry_run` | guard (`audit` in `destructiveGuard.ts`) | info, routine; `account_op` |
| `destructive_refused` (`reason`: `destructive_disabled`, `account_ops_disabled`, `confirm_missing`, `config_invalid`, `org_not_allowed`) | guard | audit; `account_op` where the decision carries it |
| `destructive_executed` | `noteExecutionSent` (from `Action1Client`) for calls inside a tool call; the guard itself when no request context exists | audit; `tool`, `method`, `path` without query, `org`, `account_op`, `body_sha256`, `caller` |
| `action_started` | `action1_execute_and_wait` in `src/tools/workflows.ts`, after the start response returns an instance id and before polling | audit; `tool`, `instance_id`, `org`, `endpoint_id`. It records that a run has started even if the client later times out |
| `http_auth_failed`, `http_host_rejected`, `http_origin_rejected`, `http_rate_limited` | `logRejection` in `src/http.ts` | audit, deduplicated per event, reason and peer per 60 s with `suppressed_since_last`; `status`, `remote_ip`, `user_agent`, plus `reason`, `host` or `origin` where relevant |
| `guard_config`, `auto_confirm_enabled` | `logStartup` in `buildServer`, once per process | info / warn. `guard_config` lists the guard flags, `redact_pii` and the toolsets |
| `http_auth_disabled`, `http_request_handler_failed`, `http_modern_handler_error` | `src/http.ts` | warn / error operational lines (not audit) |

The guard's events are described in [Destructive guard](destructive-guard.md). The send-time hook is in [Action1 client](../architecture/action1-client.md).

### From guard approval to the upstream send

`destructive_executed` is written at the moment of sending, not at approval. The guard only marks the request context; the client writes the event for the first state-changing request it actually sends. A pre-flight check that aborts the call therefore leaves no executed event.

```mermaid
sequenceDiagram
    participant Guard as Destructive guard
    participant RC as Request context
    participant Client as Action1 client
    participant Audit as Audit log
    participant Api as Action1 API
    Guard->>RC: set approvedExecution for the tool
    Guard->>Client: tool proceeds to the client call
    Client->>Client: serialise body and attach token
    Client->>Audit: noteExecutionSent writes destructive_executed
    Client->>Api: state-changing request
    Note over Client,Api: retries do not write another event
```

The diagram shows the approved path for a call inside a tool call. Each state-changing send carries its own event, so one tool call with several writes logs several `destructive_executed` lines.

Important details of the mechanism:

- The body digest is the SHA-256 of the exact JSON string the client sends. A body-less mutation records `body_sha256: null`.
- The path is logged without its query string and fragment.
- `noteExecutionSent` sets the context's `guard` state to `executed`. The `tool_call` outcome is `dry_run` or `refused` only when the guard state says so, and otherwise `ok` or `error` from the handler result.
- Refusals and previews never reach the client, so they produce no `destructive_executed` event.

## Correlation with the caller

Every request has a `RequestContext` created in `runWithRequestContext` by the `tools/call` and `resources/read` wrappers. The context carries a random `request_id`, the tool name, the upstream attempt count and last status, the resolved org, the guard state and the caller identity.

- stdio requests record `caller: { transport: "stdio" }`.
- HTTP requests record `transport: "http"`, the peer address (`remote_ip`, honouring the trust-proxy setting), the user agent truncated to 200 characters, and `token_id`: the first 12 hex characters of the SHA-256 of the accepted bearer token. The token itself is never logged.
- The caller is attached to `tool_call`, to `destructive_dry_run`, `destructive_refused` and `destructive_executed`. Rejection audit lines carry `remote_ip` and `user_agent` but not `token_id`, because they fire before a token is accepted.
- Because `destructive_executed` and `tool_call` share the `request_id`, the executed line can be joined to the call outcome. The executed line is written before `tool_call`.

## Change guidance

- **New secret-shaped key**: add it to `REDACT_KEY_PATTERNS` in `logger.ts` (credential keys such as `private_key` and `passphrase` are not covered today) and extend `tests/security/redaction.test.ts`. Keys are matched case-insensitively, and the more specific token patterns must stay before the bare `^token$` rule.
- **New secret-shaped value**: add a pattern to `REDACT_VALUE_PATTERNS`; capture the field name in group 1 so the output keeps it.
- **New personal-data field**: extend `PII_KEY` or `AD_KEY` in `pii.ts`; `piiSweep.test.ts` and `pii.test.ts` cover tool results, resource reads and errors.
- **New output path that bypasses `jsonResult`** (raw text, CSV, errors): apply `redactSecretKeys`, `redactPii` or `redactPiiInBody` yourself. This is the most common way a leak is introduced.
- **New audit event**: use `log.audit`, include `caller` from the request context, and test it in `tests/integration/auditTrail.test.ts`. Do not use `log.audit` for routine volume, because audit lines are never sampled.
- Coverage floors exist for `src/utils/pii.ts`; run `bun run test:coverage` only if you changed it substantially. `bun run test:security` is the right escalation for any redaction change.

## Tests that pin the behaviour

- `tests/security/redaction.test.ts` and `tests/unit/logger.test.ts`: free-text and key redaction in `redact`, `redactString` and `redactSecretKeys`; Buffer and circular handling; log-level handling.
- `tests/security/dryRunRedaction.test.ts`: secret-shaped keys and Bearer-shaped strings in dry-run previews; deep bodies remain fully visible.
- `tests/security/errorRedaction.test.ts`: query strings dropped from error summaries; secrets in error bodies masked at construction.
- `tests/security/pii.test.ts` and `tests/security/piiSweep.test.ts`: the PII key set against the spec; masking of tool results, resources, errors and CSV columns.
- `tests/integration/auditTrail.test.ts`: `destructive_executed` appears only for sent requests, carries the stdio caller and body digest, shares `request_id` with `tool_call`, and is written with `ACTION1_LOG_LEVEL=error`.
- `tests/unit/loggerThrottle.test.ts` and `tests/unit/loggerFatal.test.ts`: meta truncation, sampling, audit lines surviving sampling, and `logFatal` output.
