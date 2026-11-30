---
type: Domain Overview
title: MCP tool, resource and prompt surface
description: "What action1-mcp exposes to MCP hosts: curated tool families, generated per-operation tools, high-level wrappers, the raw escape hatch, action1:// resources and slash prompts, plus the registration order, toolsets, naming rules and the v0.5.0 compatibility baseline."
tags: [tools, mcp, resources, prompts, toolsets, compatibility]
openwiki:
  roles: [domain, architecture]
  change_kinds: [public-api, registration, tool-surface]
  source_paths: [src/server.ts, src/tools/registry.ts, src/tools/endpoints.ts, src/tools/execution.ts, src/tools/workflows.ts, src/tools/wrappers/index.ts, src/tools/groups.ts, src/tools/raw.ts, src/tools/generated/index.ts, src/resources/index.ts, src/prompts/index.ts]
  symbols: [buildServer, registerEndpointTools, registerExecutionTools, registerWorkflowTools, registerWrapperTools, registerGeneratedTools, registerRawTool, registerResources, registerPrompts, applyToolPolicy, toolSelected, GENERATED_TOOL_MANIFEST]
  test_paths: [tests/integration/server.test.ts, tests/integration/toolsListBaseline.test.ts, tests/integration/toolsListSchemas.test.ts, tests/integration/toolSmoke.test.ts, tests/integration/generatedTools.test.ts, tests/integration/usageDocs.test.ts, tests/unit/naming.test.ts, tests/unit/prompts.test.ts, tests/unit/serverContract.test.ts, tests/unit/wrappers.test.ts]
  invariants: ["Tool names follow action1_<verb>_<resource> (older names are grandfathered in tests/unit/naming.test.ts).", "No tool, input property, resource, resource template or prompt argument from the v0.5.0 baseline may disappear; new required inputs are forbidden.", "Every registerTool call uses a literal tool name so the codegen scanner can see it.", "Input schemas are strict: unknown arguments fail validation."]
  validation_commands: ["bunx vitest run tests/integration/toolsListBaseline.test.ts tests/integration/server.test.ts tests/unit/naming.test.ts --reporter=dot"]
verified:
  - by: openwiki/0.7.2
    at: 2026-11-30T08:07:29.008Z
sources:
  - id: openwiki-source-afe159ca18bc45b761ba9ae1
    resource: repo://src/codegen/generate.ts
  - id: openwiki-source-5c4a546583d2298e36272a2e
    resource: repo://src/codegen/naming.ts
  - id: openwiki-source-2b68006c6421e01c95988dcc
    resource: repo://src/config.ts
  - id: openwiki-source-a48aa494c09f7146771aa4d3
    resource: repo://src/prompts/index.ts
  - id: openwiki-source-19a209672808dbc8e8fb9bee
    resource: repo://src/resources/index.ts
  - id: openwiki-source-d9b845a7425932c3767a237e
    resource: repo://src/server.ts
  - id: openwiki-source-3c88137750723ca1c9652a99
    resource: repo://src/tools/automations.ts
  - id: openwiki-source-7a580268126b0612af1891da
    resource: repo://src/tools/destructiveGuard.ts
  - id: openwiki-source-3868e73bbe88ea64abc33344
    resource: repo://src/tools/execution.ts
  - id: openwiki-source-60cd73ae8e9550acef935155
    resource: repo://src/tools/generated/index.ts
  - id: openwiki-source-c23b37f990e16d1487b7004b
    resource: repo://src/tools/generated/runtime.ts
  - id: openwiki-source-adc81634e4263a8cf1b656f5
    resource: repo://src/tools/groups.ts
  - id: openwiki-source-431e7862365c20ef4dc94c0f
    resource: repo://src/tools/helpers.ts
  - id: openwiki-source-92cfd97f220c8f63785e2cac
    resource: repo://src/tools/raw.ts
  - id: openwiki-source-03082e32a7adbf02f0dfa7e2
    resource: repo://src/tools/registry.ts
  - id: openwiki-source-bc94c57fac060965a19cddcd
    resource: repo://src/tools/wrappers/index.ts
  - id: openwiki-source-09d0a761149bbb78d46e800f
    resource: repo://tests/fixtures/tools-list.baseline.json
  - id: openwiki-source-9bffbb45fdd42ee59f1d17fa
    resource: repo://tests/integration/toolsListBaseline.test.ts
  - id: openwiki-source-6c08656cc9ff9f44ede6f6fa
    resource: repo://tests/integration/usageDocs.test.ts
  - id: openwiki-source-587322630ca0c7d4ca4c25b5
    resource: repo://tests/unit/docsConsistency.test.ts
  - id: openwiki-source-e057172e1df197364caeda5a
    resource: repo://tests/unit/naming.test.ts
generated: { by: "openwiki/0.7.2", at: "2026-11-30T08:07:29.008Z" }
---

# MCP tool, resource and prompt surface

The server registers everything in `buildServer` (`src/server.ts`) on a fresh `McpServer` per call. Order matters: `applyToolPolicy` and `instrumentToolCalls` run first ([Runtime and transports](../architecture/runtime-and-transports.md)), then the `register*` functions below, then resources and prompts. Operator-level tool documentation is `docs/USAGE.md` (held in sync by `tests/integration/usageDocs.test.ts`); a generated list of every API operation and its tool is `docs/_coverage_table.md`; required Action1 role permissions per tool are in `docs/permissions.md` (generated from spec permission tags by `scripts/generate-permissions-table.mjs`). Tool counts change with each spec refresh, so do not hand-write them (`tests/unit/docsConsistency.test.ts`).

## Registration order

`buildServer` installs the server-wide policy first, then registers the families in this order:

1. `registerOrgTools`, `registerEndpointTools`, `registerTemplateTools`, `registerAutomationTools`, `registerExecutionTools`, `registerResultTools`, `registerWorkflowTools` (curated, in `src/tools/*.ts`);
2. `registerGeneratedTools` (one tool per remaining spec operation);
3. `registerWrapperTools`, `registerGroupTools`, `registerRawTool` (curated, registered after the generated set);
4. `registerResources`, then `registerPrompts`.

Duplicate names are prevented at generation time rather than by registration order: the generator skips any operation whose derived name a curated file already registers, and lists those skips in `GENERATED_SKIPPED_OPERATIONS`. The server also sets `maxToolInputElements` to `MAX_TOOL_INPUT_ELEMENTS` (100,000) and sends `serverInstructions(cfg)` as the MCP `instructions` at initialize. Those instructions tell the agent to prefer `action1_run_script`, to follow `has_more` / `next_cursor` on list tools, to use `*_summary` tools for counts, and to check `action1_get_endpoint` → `connectivity.online` before destructive calls. The destructive-guard section and the organization-allowlist section are rendered from the active configuration, so they describe what the server actually enforces.

## Two layers (ADR 0002)

```mermaid
flowchart LR
  spec["vendored OpenAPI spec"] --> gen["bun run codegen"] --> gt["src/tools/generated/index.ts"]
  gt --> rt["generated/runtime.ts runGenerated"]
  cur["curated tools src/tools/*.ts"] --> reg["registerTool (patched by applyToolPolicy)"]
  wr["wrappers/index.ts"] --> reg
  rt --> reg
  raw["raw.ts"] --> reg
  reg --> host["MCP host"]
```

*Caption: curated tools win name collisions; the generator drops any generated tool whose name a curated file already registers.*

| Family | Entry (`src/tools/`) | What it is for |
|---|---|---|
| Org / endpoints | `orgs.ts`, `endpoints.ts` | `action1_list_organizations`; cursor-paginated `action1_list_endpoints`, `action1_search_endpoints` (client-side substring), `action1_get_endpoint` (adds `connectivity.online`), `action1_endpoints_summary` (server-side counts), per-endpoint `action1_list_missing_updates` and `action1_list_vulnerabilities` |
| Execution | `execution.ts` (uses `startAction.ts` helpers) | `action1_run_script` (OS auto-route), `run_powershell`, `run_bash_macos`, `reboot_endpoint`, template tools (`deploy_update`, `deploy_package`, `uninstall_program`, `run_data_collection`, registered through `registerTemplateTool`) - all destructive-guarded, see [Script execution](../workflows/script-execution.md) |
| Results / workflows | `results.ts`, `workflows.ts`, `automations.ts`, `templates.ts` | status/output readers (`action1_get_automation_status`, `_results`, `_output`), `action1_wait_for_automation`, `action1_execute_and_wait`, `action1_list_recent_automations` and `action1_automations_summary`, action-template catalog (`action1_list_action_templates`, `action1_get_action_template`) |
| Groups | `groups.ts` | `action1_add_endpoint_to_group` / `action1_remove_endpoint_from_group` (replace generated tools that could not send the array body; payload in `src/payloads/groupContents.ts`) |
| Wrappers | `wrappers/index.ts` | composed read workflows, all annotated read-only: `audit_log_search`, `cve_remediation_plan`, `endpoint_groups_resolve` (fuzzy), `recurring_schedules`, `report_export` (CSV sanitised), `software_inventory_for_endpoint` |
| Raw | `raw.ts` | `action1_raw_request`: any documented path; writes are always account operations ([Destructive guard](../security/destructive-guard.md)) |
| Generated | `generated/index.ts` | one tool per remaining spec operation, shared runtime in `generated/runtime.ts` ([Codegen and spec](../workflows/codegen-and-spec.md)) |

Shared modules that register no tool themselves: `registry.ts` (policy and call instrumentation), `destructiveGuard.ts` (guard shapes and decisions), `orgScope.ts` and `actionParams.ts` (organization allowlist and action-parameter checks), `helpers.ts` (output shapes, `runTool`, list formatting), `startAction.ts` (script and policy-instance requests). A new curated module under `src/tools/` is picked up by the codegen scanner automatically (see below), so it must also be added to this table and to `docs/USAGE.md`.

Curated readers never hard-code Action1 field names: they go through `src/spec/entities.ts` (spec name first, legacy name second; spec values recorded in `SPEC_USAGE` and checked by `tests/unit/specContract.test.ts`). Action1 timestamps (`YYYY-MM-DD_HH-MM-SS`) go through `src/spec/time.ts`.

## Generated tools and the shared runtime

`src/tools/generated/index.ts` is produced by `src/codegen/generate.ts` and must not be edited by hand; its header names the spec it was built from. Each emitted tool carries an entry in `GENERATED_TOOL_MANIFEST` (name, operationId, method, path, destructive flag) and calls `runGenerated` in `generated/runtime.ts`. The runtime is hand-written and is never overwritten by codegen. `runGenerated` validates the path (`assertSafeApiPath`), checks organization scope on the body and action parameters before the destructive guard so dry-run previews stay accurate, then either walks upstream pages (`cursor` or `auto_paginate`), returns one capped page with `has_more` / `next_cursor` for paginated operations, or returns a capped single response. Destructive operations go through `runDestructive`. The codegen header itself is the source of truth for how many operations were emitted in a given build, and that number changes with each spec refresh.

## Curated-name scanner

The codegen decides which generated operations to skip by scanning every `.ts` file under `src/tools/` except `generated/` (`curatedSourceFiles` in `src/codegen/generate.ts`). `extractCuratedToolNames` in `src/codegen/naming.ts` recognises two literal forms: `server.registerTool("action1_...", ...)` and `name: "action1_..."` inside a spec object (how `registerTemplateTool` passes its tool name). `tests/integration/generatedTools.test.ts` cross-checks the scanned set against what the real server registers, so an invisible registration fails the test instead of crashing at startup with a duplicate name. For this reason every curated tool name must be a string literal at its registration site; a name built from a variable is invisible to the scanner.

## Resources and prompts

- Resources (`src/resources/index.ts`, all JSON, errors mapped through `safeResourceRead`): `action1://me`, `action1://orgs`, `action1://templates`, `action1://reports`, and templates `action1://endpoints/{orgId}`, `action1://vulnerabilities/{orgId}`, `action1://groups/{orgId}`. The two big lists load fully before capping (backlog item).
- Prompts (`src/prompts/index.ts`): `patch-windows-fleet`, `audit-vulnerabilities`, `triage-offline-endpoints`, `run-script-fleetwide`, `software-inventory-sweep`, `check-my-permissions`. Prompt arguments are strings; destructive steps must default to `dry_run: true` and ask the user before executing. `tests/integration/runScriptFleetwide.test.ts` replays the prompt's prescribed call.

## Toolsets and annotations

`ACTION1_TOOLSETS` (`all` | `read` | `curated`, intersection) is applied at registration by `toolSelected`: `read` keeps `readOnlyHint:true` tools, `curated` drops names in `GENERATED_TOOL_MANIFEST`. Consequently every new tool must set `annotations` honestly (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`); a mutating tool marked read-only would survive `ACTION1_TOOLSETS=read`. Destructive tools stay visible without `ACTION1_ALLOW_DESTRUCTIVE` so previews work.

Input schemas are strict: `applyToolPolicy` wraps every registered `z.object` in `.strict()`, so an unknown or misspelled argument is a validation error. Output schemas are permissive `.passthrough()` objects (`listOutputShape`, `cursorListOutputShape`, `singleObjectOutputShape`, `objectOutputShape(fields)` in `src/tools/helpers.ts`) so extra upstream keys never fail host validation. Result formatting and size limits live in [Output shaping and pagination](output-and-pagination.md).

Every `tools/call` runs inside its own request context and writes one `tool_call` log event, including unknown tools and input-validation failures, because `instrumentToolCalls` wraps the SDK's request handler. `resources/read` gets a request context too (without the `tool_call` event) so its upstream calls carry the request's cancellation signal.

## Compatibility contract

`tests/fixtures/tools-list.baseline.json` (written by `scripts/tools-list-snapshot.mjs` from the v0.5.0 build) is the public-surface baseline. `tests/integration/toolsListBaseline.test.ts` fails on removed tools, input properties, resources, prompt arguments, new required inputs, changed annotations or dropped output schemas; additions pass. It does not compare input types or enums (several were narrowed deliberately in 0.6.0). CI also runs `scripts/assert-baseline-tools.mjs` against a built server snapshot ([Build, release and CI](../delivery/build-release-and-ci.md)).

Tool naming is pinned by `tests/unit/naming.test.ts`: every generated and curated name must match `action1_<verb>_<resource>` with a verb from the test's allowed set, except the legacy names in its grandfathered list (for example `action1_raw_request`, `action1_search`, `action1_endpoints_summary`). Those legacy names must stay exposed; the test fails if one disappears, so a silent rename cannot pass.

## Change recipes

See [Change recipes](../workflows/change-recipes.md) for adding a curated tool, wrapper, resource, prompt, or overriding a generated tool. Consumer-facing smoke for any new tool: it must appear in `tools/list` through the in-memory harness (`tests/helpers/mcpHarness.ts`, `connectHarness`) and in `docs/USAGE.md`.
