---
type: Security Control
title: Destructive guard, account operations and organization scope
description: "How every state-changing call is gated: dry_run default, the ACTION1_ALLOW_DESTRUCTIVE, ACTION1_ALLOW_ACCOUNT_OPS and ACTION1_DESTRUCTIVE_AUTO_CONFIRM switches, per-call confirm, the ACTION1_ALLOWED_ORG_IDS organization allowlist with ACTION1_ALLOW_ENTERPRISE_OPS, the refusal reasons, and the audit events each decision emits."
tags: [security, guard, destructive, org-scope, audit]
openwiki:
  roles: [architecture, domain]
  change_kinds: [security, lifecycle, public-api]
  source_paths: [src/tools/destructiveGuard.ts, src/tools/orgScope.ts, src/tools/raw.ts, src/utils/audit.ts, src/server.ts]
  symbols: [guardPolicy, decideDestructive, checkDestructiveGuard, runDestructive, destructiveGuardShape, isAccountOperation, guardInstructions, autoConfirmWarning, assertMutationOrgScope, assertPayloadOrgsAllowed, assertPathOrgAllowed, noteExecutionSent]
  test_paths: [tests/unit/destructiveGuard.test.ts, tests/security/destructiveGuard.matrix.test.ts, tests/security/mutationSweep.test.ts, tests/security/orgAllowlist.test.ts, tests/security/rawRequestSweep.test.ts, tests/security/dryRunRedaction.test.ts, tests/unit/serverContract.test.ts, tests/integration/auditTrail.test.ts, tests/integration/generatedTools.test.ts, tests/integration/rawRequest.test.ts]
  invariants: ["dry_run defaults to true in every mode; a preview never depends on the execution switches, but it does apply the organization scope.", "Execution check order: master switch (ACTION1_ALLOW_DESTRUCTIVE), account-ops switch (ACTION1_ALLOW_ACCOUNT_OPS), per-call confirm (confirm:\"YES\" unless ACTION1_DESTRUCTIVE_AUTO_CONFIRM).", "An unloadable config refuses execution (fail closed) but previews remain available, and the organization scope check is skipped for them.", "destructive_executed is written by the client right before the request is sent, never by the guard alone (outside a request context the guard writes it)."]
  validation_commands: ["bunx vitest run tests/unit/destructiveGuard.test.ts tests/security/destructiveGuard.matrix.test.ts tests/security/orgAllowlist.test.ts --reporter=dot"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-15T00:25:14.572Z
sources:
  - id: openwiki-source-94752f20439543d99bd6c857
    resource: repo://docs/adr/0003-destructive-guard.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-1bed0292ee828a19c8d44595
    resource: repo://src/client/action1Client.ts
  - id: openwiki-source-48b301e8506d048c06713b9b
    resource: repo://src/codegen/curated-overrides.ts
  - id: openwiki-source-afe159ca18bc45b761ba9ae1
    resource: repo://src/codegen/generate.ts
  - id: openwiki-source-2b68006c6421e01c95988dcc
    resource: repo://src/config.ts
  - id: openwiki-source-d9b845a7425932c3767a237e
    resource: repo://src/server.ts
  - id: openwiki-source-bd9885c367ac61a0f6e7a108
    resource: repo://src/tools/actionParams.ts
  - id: openwiki-source-7a580268126b0612af1891da
    resource: repo://src/tools/destructiveGuard.ts
  - id: openwiki-source-c23b37f990e16d1487b7004b
    resource: repo://src/tools/generated/runtime.ts
  - id: openwiki-source-26435311c10e8c6815eea1b3
    resource: repo://src/tools/orgScope.ts
  - id: openwiki-source-92cfd97f220c8f63785e2cac
    resource: repo://src/tools/raw.ts
  - id: openwiki-source-76a2a3a057e0fb193f48a6b3
    resource: repo://src/tools/workflows.ts
  - id: openwiki-source-a123591e3c2028ab6e2ba57a
    resource: repo://src/utils/audit.ts
  - id: openwiki-source-ef543f3db14bcbedc0118559
    resource: repo://tests/integration/auditTrail.test.ts
  - id: openwiki-source-11b6d302962c3769e4152016
    resource: repo://tests/integration/generatedTools.test.ts
  - id: openwiki-source-1a5ebe2419179f603ae085b3
    resource: repo://tests/security/destructiveGuard.matrix.test.ts
  - id: openwiki-source-0fd5e1de2390d63f04dbc9e3
    resource: repo://tests/security/dryRunRedaction.test.ts
  - id: openwiki-source-7143d2392591e9021e32e61b
    resource: repo://tests/security/mutationSweep.test.ts
  - id: openwiki-source-5faa4bd061a361d1a0665b72
    resource: repo://tests/security/orgAllowlist.test.ts
  - id: openwiki-source-27a4fe4b179b4ccadc77f93f
    resource: repo://tests/security/rawRequestSweep.test.ts
  - id: openwiki-source-511f7fe817dccf6bd306993e
    resource: repo://tests/unit/destructiveGuard.test.ts
  - id: openwiki-source-21e0395d38c4276a1d8937c6
    resource: repo://tests/unit/serverContract.test.ts
  - id: openwiki-source-fbadcd8591b65031efaaedce
    resource: repo://vitest.config.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-15T00:25:14.572Z" }
---

# Destructive guard, account operations and organization scope

Consult this page when adding or changing any tool that sends POST/PUT/PATCH/DELETE, touching the env switches that gate execution, or changing org allowlist behaviour. Rationale is recorded in `docs/adr/0003-destructive-guard.md`; the operator-facing description is `docs/SECURITY.md`.

**Threat model in one line**: the model sets `confirm` and `dry_run` itself, so they only prevent accidents. What actually bounds blast radius is the env switches, `ACTION1_ALLOWED_ORG_IDS`, `ACTION1_TOOLSETS`, the Action1 API role and the host's tool-approval UI. Do not describe the arguments as an authorization boundary.

## Where the guard sits and what else applies

The guard is one layer in front of the state-changing request. It does not replace the others, and each of them has its own tests:

| Layer | What it adds | Proven by |
|---|---|---|
| Guard (`src/tools/destructiveGuard.ts`) | dry-run default, env switches, account-ops opt-in, per-call confirm | `tests/security/destructiveGuard.matrix.test.ts`, `tests/unit/destructiveGuard.test.ts` |
| Org scope (`src/tools/orgScope.ts`, `resolveOrgId`) | `ACTION1_ALLOWED_ORG_IDS` for ids in arguments, bodies, queries, paths and scope entries | `tests/security/orgAllowlist.test.ts` |
| Handler pre-checks | `assertSafeApiPath`, action-param checks, org checks before the guard | `tests/unit/runtime.test.ts` (dot-segment path refused before the guard), `tests/security/rawRequestSweep.test.ts` |
| Client (`src/client/action1Client.ts`) | `destructive_executed` written before the first send; redirects are never followed; a write is not retried after it may have reached Action1 | `tests/security/mutationSweep.test.ts` (write sent exactly once, also on a 502) |
| Upstream and host | the Action1 API role of the credential; the host's tool-approval UI | outside this repository |

Tool selection (`ACTION1_TOOLSETS`) also narrows what the model can reach, but it is a registration filter, not a per-call check.

## Decision logic (`src/tools/destructiveGuard.ts`)

```mermaid
flowchart TD
  S["Handler pre-checks: safe path, org ids in body and query, action params"] --> L{"config loads?"}
  L -- no --> D{"dry_run true or omitted?"}
  L -- yes --> O{"org scope refuses the mutation?"}
  O -- yes --> R1["refused: org_not_allowed"]
  O -- no --> D
  D -- yes --> V["dry_run preview with redacted would_send"]
  D -- no --> C{"config loads?"}
  C -- no --> R2["refused: config_invalid"]
  C -- yes --> E{"ACTION1_ALLOW_DESTRUCTIVE on?"}
  E -- no --> R3["refused: destructive_disabled"]
  E -- yes --> A{"account operation and ACTION1_ALLOW_ACCOUNT_OPS off?"}
  A -- yes --> R4["refused: account_ops_disabled"]
  A -- no --> F{"confirm YES, or ACTION1_DESTRUCTIVE_AUTO_CONFIRM on?"}
  F -- no --> R5["refused: confirm_missing"]
  F -- yes --> EX["approvedExecution recorded, then perform runs"]
```

*Caption: `checkDestructiveGuard` runs the org scope check, then `decideDestructive`. It returns a ready-made `CallToolResult` for previews and refusals, or `null` when the call may execute. The org scope check runs for previews too, so a preview never shows a request the server would refuse; it is skipped when the configuration cannot be loaded.*

- **Order of the execution checks**: `decideDestructive` returns the preview first, when `dry_run` is true or omitted, and reads no switch for it. Only a call that asks to execute reads the flags, and it checks the master switch, then the account-operations switch, then the per-call confirmation. The pure decision is in `decideDestructive`; the test matrix covers all six axes (`ACTION1_ALLOW_DESTRUCTIVE`, `ACTION1_DESTRUCTIVE_AUTO_CONFIRM`, `ACTION1_ALLOW_ACCOUNT_OPS`, `confirm`, `dry_run`, operation kind).
- **Single source of truth**: `guardPolicy(flags)` feeds `decideDestructive`, `guardInstructions` (the "Destructive guard" section of the server instructions, built in `serverInstructions` in `src/server.ts`) and `autoConfirmWarning` (the start-up warning). `tests/unit/serverContract.test.ts` checks the instruction text and the warning against the decisions for all eight combinations of the three switches. If you change policy, change it in `guardPolicy` only.
- **Switch reading**: the guard reads the switches through `loadConfig()`, never `process.env`. The flags are strict: `true`/`1`/`yes` or `false`/`0`/`no` (case-insensitive, surrounding whitespace ignored); any other value aborts startup ([Configuration](../architecture/configuration.md)).
- **Auto-confirm** (`ACTION1_DESTRUCTIVE_AUTO_CONFIRM`) waives only the per-call `confirm:"YES"`. It does not flip `dry_run`, and it does not bypass `ACTION1_ALLOW_DESTRUCTIVE` (`tests/unit/destructiveGuard.test.ts`). A start-up warning is logged when it is on.

### Account operations

`isAccountOperation(toolName, method, path)` is true for:

- any method other than GET or HEAD on `/users`, `/roles`, `/enterprise`, `/organizations` or `/subscription` (the path and everything below it), or exactly `/me`;
- every non-GET/HEAD call of `action1_raw_request`, because its path is free-form.

The path is compared without its query string, case-insensitively. Account operations need `ACTION1_ALLOW_ACCOUNT_OPS` in addition to `ACTION1_ALLOW_DESTRUCTIVE`. Other destructive calls need only the master switch and the confirmation. The matrix test runs `DELETE /users/u1` as the account case and `POST /endpoints/groups/o1` as the ordinary case.

### Refusal reasons

Every refusal returns an error result and writes a `destructive_refused` audit event whose `reason` is one of these values:

| `reason` | When | Text and enforcement |
|---|---|---|
| `destructive_disabled` | `dry_run:false` and `ACTION1_ALLOW_DESTRUCTIVE` is off | names `ACTION1_ALLOW_DESTRUCTIVE` (`REFUSAL_TEXT`) |
| `account_ops_disabled` | account operation, `ACTION1_ALLOW_ACCOUNT_OPS` is off | names both switches |
| `confirm_missing` | no `confirm:"YES"` and auto-confirm is off | names the `confirm` argument |
| `config_invalid` | `dry_run:false` and the configuration cannot be loaded | fail closed; a preview is still returned |
| `org_not_allowed` | `assertMutationOrgScope` throws (see below) | the message from `assertMutationOrgScope` or `assertOrgAllowed` |

`RefusalReason` in the code covers the first three; `config_invalid` and `org_not_allowed` are passed to the audit event directly.

### Previews and fail-closed configuration

- **Previews**: the preview result has `dry_run: true`, `tool`, `would_send` (method, path, body and description) and `next_step`. The body passes through `redactPreview`, so credential-shaped values inside e.g. `script_text` do not reach the model context; other values stay visible, because the preview is what a person confirms. Query parameters passed as a separate `query` argument are not in the preview; a query string written into a raw path is (known gap, [Backlog](../quickstart.md#backlog)).
- **Unloadable configuration**: when `loadConfig()` throws, the org scope check is skipped and a preview is still returned (`tests/security/destructiveGuard.matrix.test.ts`, "without a loadable config"). Execution is refused as `config_invalid` even when every switch is set in `process.env`.
- **Audit events**: `destructive_dry_run` (info), `destructive_refused` and `destructive_executed` (via `log.audit`: always written, regardless of `ACTION1_LOG_LEVEL`, never throttled). The guard sets `rc.guard` so the final `tool_call` line reports `outcome` as `dry_run`, `refused` or `ok`. Arguments and `redactPreview` rules are described in [Redaction and audit](redaction-and-audit.md).
- **Execution event ordering**: on approval the guard only stores `rc.approvedExecution`. `Action1Client.request` calls `noteExecutionSent` right before the first send of each non-safe request (method, query-stripped path, SHA-256 of the serialised body, caller); retries of the same request do not log again. A call that a later pre-flight check aborts is therefore never logged as executed. Outside a request context (scripts and tests) the guard logs the event itself.
- **Pre-checks are outside the guard**: checks that run in the handler before `checkDestructiveGuard` (safe path, body org ids, action params) throw before the guard decides, so they are not `destructive_*` audit events.
- **Previews may read upstream**: some previews need a read-only lookup (script tools GET the endpoint to detect the OS; policy and automation creates read software-repository versions through `checkActionParams`), so a preview is not always free of upstream calls ([Script execution](../workflows/script-execution.md)).

## Organization scope

`ACTION1_ALLOWED_ORG_IDS` (comma-separated UUIDs, lowercased by `loadConfig`) is enforced at four points. Every check is a no-op while the allowlist is empty.

1. **Tool argument**: `resolveOrgId` calls `assertOrgAllowed` in `src/config.ts` for the `org_id` argument or `ACTION1_ORG_ID` ([Configuration](../architecture/configuration.md)).
2. **Bodies and queries**: `assertPayloadOrgsAllowed` (`src/tools/orgScope.ts`) collects values under keys matching `ORG_KEY` (`orgId`, `organization_ids`, `target_organization_id`, any separator style or case) at any depth up to 64; deeper bodies are refused while the allowlist is set. Used by generated tools (`runGenerated` in `src/tools/generated/runtime.ts`) and by `action1_raw_request` for its query, inline query and body.
3. **Mutation scope**: `assertMutationOrgScope`, invoked inside `checkDestructiveGuard` *before* the dry-run branch, so previews are refused too. Every organization named in the body must be allowed. Unless `ACTION1_ALLOW_ENTERPRISE_OPS` is on, the path must contain an allowed org id, and every scope entry (`include_scope`, `exclude_scope`, `scope`, `scoped_*`) must name an organization.
4. **Free-form raw paths**: `assertPathOrgAllowed` for `action1_raw_request`. While an allowlist is set, the path must match a documented template from `GENERATED_TOOL_MANIFEST` or `GENERATED_SKIPPED_OPERATIONS`; otherwise its organization cannot be checked and it is refused. This also applies to raw GET paths.

### Scope entries and enterprise-wide mutations

- A scope entry of type `Organization` names its organization in `object` (or `organization_id` for update approvals) and is bound to it. `Report` and `AdvancedSettingTemplate` entries are bound only when they carry an allowed `organization_id`.
- Any other entry (`Enterprise`, `Group`, `AdHocScript`, a missing type) is never bound, even with an `organization_id`. Such a mutation fails closed unless `ACTION1_ALLOW_ENTERPRISE_OPS` is on.
- Enterprise-wide paths (for example `/settings/all`, `/scripts/all`, `/roles`, `/enterprise`, `/organizations`) name no allowed organization and are refused for the same reason, unless the opt-in is set.
- The refusal text names the cause (`its path names no allowed organization`, `the body contains a ... scope entry`) and points at `ACTION1_ALLOW_ENTERPRISE_OPS=true`. The opt-in applies only while the allowlist is set; it does not lift the body-organization check.

## Where the guard is applied

| Tool family | How |
|---|---|
| Curated execution tools | `startAction()` -> `runDestructive` ([Script execution](../workflows/script-execution.md)); `startAction` checks action params first and sends the POST with `retry: false` |
| `action1_execute_and_wait` (`src/tools/workflows.ts`) | checks action params, then calls `checkDestructiveGuard` directly, then its own POST |
| Group membership tools (`src/tools/groups.ts`) | `runDestructive` |
| Generated POST/PUT/PATCH/DELETE tools | `runGenerated({ destructive })` calls `runDestructive`; the generator emits `destructiveGuardShape` for every operation that is not GET/HEAD, unless its operationId is in `READISH_OPERATION_IDS` (empty) ([Codegen and spec](../workflows/codegen-and-spec.md)) |
| `action1_raw_request` (`src/tools/raw.ts`) | GET/HEAD skip the guard but pass the path and org checks; every other method goes through `runDestructive` and is always an account operation |

`READISH_OPERATION_IDS` is the only exemption and it is restricted to POST operations; titles are never consulted (`classifyOperation` in `src/codegen/generate.ts`).

## Rules and the tests that prove them

| Rule | Enforced in | Tests |
|---|---|---|
| Preview by default; no execution without `dry_run:false` | `decideDestructive` | `tests/security/destructiveGuard.matrix.test.ts`, `tests/unit/destructiveGuard.test.ts` |
| Master switch, account-ops switch, confirm, in that order | `decideDestructive` | `tests/security/destructiveGuard.matrix.test.ts` |
| Auto-confirm waives only `confirm` | `decideDestructive`, `autoConfirmWarning` | `tests/unit/destructiveGuard.test.ts`, `tests/unit/serverContract.test.ts` |
| Instructions and start-up warning match the decisions | `guardInstructions`, `autoConfirmWarning` | `tests/unit/serverContract.test.ts` |
| Fail closed on an unloadable config | `checkDestructiveGuard` | `tests/security/destructiveGuard.matrix.test.ts` |
| Preview body redacted | `checkDestructiveGuard`, `redactPreview` | `tests/security/dryRunRedaction.test.ts` |
| Foreign org refused before any request, previews included | `assertMutationOrgScope`, `assertOrgAllowed`, `assertPayloadOrgsAllowed` | `tests/security/mutationSweep.test.ts`, `tests/security/orgAllowlist.test.ts` |
| Enterprise-wide and unbound scope refused unless `ACTION1_ALLOW_ENTERPRISE_OPS` | `assertMutationOrgScope` | `tests/security/orgAllowlist.test.ts` |
| Raw paths without a documented template refused while the allowlist is set | `assertPathOrgAllowed` | `tests/security/rawRequestSweep.test.ts`, `tests/security/orgAllowlist.test.ts` |
| Every raw method previews, is refused or sent once | `registerRawTool`, `runDestructive` | `tests/security/rawRequestSweep.test.ts` |
| Every state-changing tool sends its write exactly once, also on a 502 | client, tool handlers | `tests/security/mutationSweep.test.ts` |
| Every generated mutating tool advertises `destructiveHint` | generator, `destructiveGuardShape` | `tests/integration/generatedTools.test.ts` |
| `destructive_executed` and audit events | `noteExecutionSent`, `audit` | `tests/integration/auditTrail.test.ts` |

## Change guidance

- **New mutating tool**: spread `...destructiveGuardShape` into the input, annotate `readOnlyHint:false, destructiveHint:true`, and send through `runDestructive` or `startAction` with a `preview` of exactly what will be sent. `tests/security/mutationSweep.test.ts` executes every state-changing tool of `tools/list` (curated and generated) against a spec-backed fake API and checks the write is sent exactly once, also when the upstream answers 502.
- **New account-level path family**: extend `ACCOUNT_PATH` and the matrix tests.
- **New flag**: add it to `GuardFlags` and `guardPolicy`, to `ENV_VARS` ([Configuration](../architecture/configuration.md)), to the instruction text, and to `tests/security/destructiveGuard.matrix.test.ts`; keep the check order (switch, account ops, confirm).
- **New org-bearing field**: a key that is not matched by `ORG_KEY` or `SCOPE_LIST_KEY` escapes the body check. Extend those patterns and `tests/security/orgAllowlist.test.ts` together.
- Never read env vars directly in guard code; go through `loadConfig()`.
- Escalate to the broader `bun run test:security` (it runs `tests/security`) when touching `orgScope.ts`, `redactPreview` or the audit path. `vitest.config.ts` sets per-file coverage floors for `src/tools/destructiveGuard.ts`, `src/tools/orgScope.ts` and `src/tools/raw.ts`; run `bun run test:coverage` only if you change those floors or the code under them substantially.
- Known open items (bracketed org keys, scope-key spellings) are listed in `BACKLOG.md` and in the quickstart [Backlog](../quickstart.md#backlog).
