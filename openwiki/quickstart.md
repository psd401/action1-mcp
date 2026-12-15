---
type: Quickstart
title: Action1 MCP server wiki quickstart
description: "Entry point to the OpenWiki knowledge base for the unofficial Action1 RMM MCP server (psd401 fork): what the repository is, how the wiki sections map onto the reading order, a task-routing table from change area to source entry points, symbols, focused tests and minimal validation, and the verified gaps still without a page."
tags: [quickstart, navigation, action1, mcp, routing]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-15T00:25:14.572Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-98396f2fbf8466b8b1bcb0a1
    resource: repo://src/http.ts
  - id: openwiki-source-d1fbef09192ffbab6eff0bc2
    resource: repo://src/index.ts
  - id: openwiki-source-d9b845a7425932c3767a237e
    resource: repo://src/server.ts
  - id: openwiki-source-7a580268126b0612af1891da
    resource: repo://src/tools/destructiveGuard.ts
  - id: openwiki-source-03082e32a7adbf02f0dfa7e2
    resource: repo://src/tools/registry.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-15T00:25:14.572Z" }
---

# Action1 MCP server: wiki quickstart

## What this repository is

An **unofficial Model Context Protocol (MCP) server for the Action1 RMM REST API** (psd401 fork of `mguttmann/action1-mcp`, not affiliated with Action1). It runs as a Node.js 22.12+ process over **stdio** (default) or **stateless Streamable HTTP** (`--http`, POST `/mcp`), and exposes `action1_*` tools, `action1://` resources and prompts. Tools can run scripts on every managed endpoint, so a server-side **destructive guard** (dry-run by default, env switches, per-call confirmation, org allowlist) sits in front of every state-changing call. The package is `private`, builds with `tsc` under bun, ships the server as a reproducible **MCPB bundle** for Claude Desktop, and has no publish step.

Read in this order: the [architecture overview](architecture/overview.md) for the layer map and the lifecycle of one tool call, then the domain, security and workflow pages the routing table points to, then operations and integrations for running and connecting the server, and finally delivery and testing for how changes are built and checked.

## How the wiki is organized

| Section | Pages | Read it when |
|---|---|---|
| Architecture | [overview](architecture/overview.md), [runtime and transports](architecture/runtime-and-transports.md), [configuration](architecture/configuration.md), [Action1 client](architecture/action1-client.md) | You need the layer map, the startup path, env parsing or upstream HTTP behavior. |
| Domain | [tool surface](domain/tool-surface.md), [output shaping and pagination](domain/output-and-pagination.md) | You change what tools, resources or prompts expose, or how list output is sized and paged. |
| Security | [destructive guard and org scope](security/destructive-guard.md), [redaction, logging and audit](security/redaction-and-audit.md) | You touch a state-changing call, an org argument, a log line or an audit event. |
| Workflows | [script execution](workflows/script-execution.md), [codegen and spec](workflows/codegen-and-spec.md), [change recipes](workflows/change-recipes.md) | You change script, reboot, deploy or wait flows, the pinned spec or the generator, or add a tool. |
| Operations | [deployment, startup and secrets](operations/deployment-and-secrets.md) | You run the server, choose stdio or HTTP, handle the HTTP token, or diagnose startup refusals. |
| Integrations | [MCP hosts and protocol compatibility](integrations/mcp-hosts-and-protocol.md) | You connect a host or client, change the initialize instructions, or check protocol-version behavior. |
| Delivery | [build, release and CI](delivery/build-release-and-ci.md) | You change the MCPB bundle, the release chain or a GitHub workflow. |
| Testing | [test strategy](testing/test-strategy.md) | You choose which tests to run, or change a test layer or the coverage ratchet. |

## Task routing

Run focused tests with `bunx vitest run <file> --reporter=dot` (quiet on success, full diagnostics on failure). Before a PR, run `bun run check`.

| Change area | Wiki page | Source entry points | Key symbols | Focused tests | Minimal validation |
|---|---|---|---|---|---|
| Add or change a curated tool | [change recipes](workflows/change-recipes.md), [tool surface](domain/tool-surface.md) | `src/tools/*.ts`, `src/server.ts`, `src/tools/registry.ts` | `buildServer`, `applyToolPolicy`, `instrumentToolCalls`, `runTool`, `orgIdShape`, `destructiveGuardShape` | `tests/unit/naming.test.ts`, `tests/integration/server.test.ts`, `tests/integration/usageDocs.test.ts` | `bunx vitest run tests/integration/server.test.ts --reporter=dot` |
| Generated tools, spec refresh, naming | [codegen and spec](workflows/codegen-and-spec.md) | `src/codegen/generate.ts`, `src/codegen/curated-overrides.ts`, `src/tools/generated/runtime.ts` | `SKIP_OPERATION_IDS`, `READISH_OPERATION_IDS`, `runGenerated` | `tests/integration/generatedTools.test.ts`, `tests/unit/specSha.test.ts`, `tests/unit/runtime.test.ts` | `bun run codegen && git diff --stat` |
| Destructive guard, account ops, org allowlist | [destructive guard](security/destructive-guard.md) | `src/tools/destructiveGuard.ts`, `src/tools/orgScope.ts`, `src/tools/raw.ts` | `decideDestructive`, `checkDestructiveGuard`, `assertMutationOrgScope` | `tests/security/destructiveGuard.matrix.test.ts`, `tests/security/orgAllowlist.test.ts`, `tests/security/mutationSweep.test.ts` | `bun run test:security` |
| Redaction, PII masking, logs, audit events | [redaction and audit](security/redaction-and-audit.md) | `src/utils/logger.ts`, `src/utils/pii.ts`, `src/utils/audit.ts` | `redactSecretKeys`, `redactPii`, `log.audit`, `noteExecutionSent` | `tests/security/pii.test.ts`, `tests/integration/auditTrail.test.ts` | `bun run test:security` |
| Environment variables and config validation | [configuration](architecture/configuration.md) | `src/config.ts`, `src/keychain.ts`, `.env.example` | `EnvSchema`, `ENV_VARS`, `loadConfig`, `resolveOrgId` | `tests/unit/config.test.ts`, `tests/unit/configEnv.test.ts`, `tests/unit/mcpbManifest.test.ts` | `bunx vitest run tests/unit/config.test.ts --reporter=dot` |
| CLI flags, stdio or HTTP startup, secrets, operator setup | [deployment, startup and secrets](operations/deployment-and-secrets.md) | `src/index.ts`, `src/http.ts`, `src/keychain.ts` | `parseArgs`, `startStdio`, `isEntryPoint`, `assertHttpStartupConfig` | `tests/unit/cli.test.ts`, `tests/integration/httpEntry.test.ts`, `tests/unit/keychain.test.ts` | `bunx vitest run tests/unit/cli.test.ts --reporter=dot` |
| MCP host connection, initialize instructions, protocol versions | [MCP hosts and protocol](integrations/mcp-hosts-and-protocol.md) | `src/server.ts`, `src/index.ts`, `src/http.ts` | `serverInstructions`, `buildServer`, `startStdio`, `createHttpApp` | `tests/unit/serverContract.test.ts`, `tests/integration/protocolVersions.test.ts`, `tests/integration/httpModernProtocol.test.ts` | `bunx vitest run tests/integration/protocolVersions.test.ts --reporter=dot` |
| HTTP transport, auth, rate limit, Host/Origin | [runtime and transports](architecture/runtime-and-transports.md) | `src/http.ts`, `src/index.ts`, `src/utils/bearerAuth.ts` | `createHttpApp`, `assertHttpStartupConfig`, `checkBearerHeader` | `tests/integration/httpTransport.test.ts`, `tests/integration/httpEntry.test.ts`, `tests/unit/bearerAuth.test.ts` | `bunx vitest run tests/integration/httpTransport.test.ts --reporter=dot` |
| Upstream calls: tokens, retry, timeouts, errors | [Action1 client](architecture/action1-client.md) | `src/client/action1Client.ts`, `src/client/auth.ts`, `src/client/retry.ts` | `Action1Client.request`, `TokenProvider`, `assertSafeApiPath` | `tests/unit/clientReliability.test.ts`, `tests/unit/auth.test.ts`, `tests/security/redirect.test.ts` | `bunx vitest run tests/unit/clientReliability.test.ts --reporter=dot` |
| List output size, cursors, Markdown tables | [output and pagination](domain/output-and-pagination.md) | `src/tools/helpers.ts`, `src/utils/cursor.ts`, `src/utils/capOutput.ts` | `jsonResult`, `pagedListResult`, `pagedFetch`, `compactItem` | `tests/unit/cursor.test.ts`, `tests/integration/listCorrectness.test.ts`, `tests/performance/cap.test.ts` | `bun run test:performance` |
| Script, reboot, deploy and wait workflows | [script execution](workflows/script-execution.md) | `src/tools/startAction.ts`, `src/tools/execution.ts`, `src/tools/workflows.ts`, `src/payloads/*.ts` | `startAction`, `resolveScriptPlatform`, `waitForInstance` (private to `workflows.ts`) | `tests/unit/execution.test.ts`, `tests/integration/workflows.test.ts`, `tests/unit/macOsBash.payload.test.ts` | `bunx vitest run tests/integration/workflows.test.ts --reporter=dot` |
| Resources, prompts, toolsets, tools/list compatibility | [tool surface](domain/tool-surface.md) | `src/resources/index.ts`, `src/prompts/index.ts`, `src/tools/registry.ts` | `toolSelected`, `applyToolPolicy`, `registerResources`, `registerPrompts` | `tests/integration/toolsListBaseline.test.ts`, `tests/unit/prompts.test.ts`, `tests/unit/safeResourceRead.test.ts` | `bunx vitest run tests/integration/toolsListBaseline.test.ts --reporter=dot` |
| MCPB bundle, CI, no-publish rules | [build, release and CI](delivery/build-release-and-ci.md) | `scripts/build-mcpb.sh`, `mcpb/manifest.json`, `.github/workflows/ci.yml` | scripts `build:mcpb`, `check` | `tests/unit/releaseChain.test.ts`, `tests/unit/psdFork.test.ts` | `bunx vitest run tests/unit/releaseChain.test.ts --reporter=dot` |
| Any change, before a PR | [test strategy](testing/test-strategy.md) | `package.json` scripts | `check` | whole suite | `bun run check` |

## Backlog

Verified gaps: areas that still have no dedicated wiki page or where the wiki stops at a summary. Areas that now have a page (startup and secrets, MCP hosts and protocol, codegen and spec, script execution, tests) are not listed here.

- **Payload builders** (`src/payloads/*.ts`): summarized in [script execution](workflows/script-execution.md) and [change recipes](workflows/change-recipes.md). Field-by-field macOS and Windows payload contracts are not in the wiki; they are pinned by `tests/unit/*payload.test.ts`.
- **Spec entity readers** (`src/spec/entities.ts`, `src/spec/time.ts`): the spec-first, legacy-second reader contract is described in [tool surface](domain/tool-surface.md) and [codegen and spec](workflows/codegen-and-spec.md), but there is no per-entity reference of the fields and status sets each reader covers.
- **LLM evaluation harness** (`evals/action1-eval.xml`, `evals/README.md`): [test strategy](testing/test-strategy.md) covers only the server-side answer check in `tests/integration/evals.test.ts`. The LLM-driven harness is not run by the test suite and has no wiki page.
- **Known defects and hardening items**: tracked in the repository's own `BACKLOG.md`; this wiki links to it rather than copying it.
- **User-facing docs** (`docs/USAGE.md`, `docs/FAQ.md`, `docs/TROUBLESHOOTING.md`, `docs/GOTCHAS.md`, `docs/EXAMPLES.md`, `docs/permissions.md`): no wiki page summarizes them. They remain authoritative for operators, and the wiki summarizes behavior rather than replacing them. `docs/DEPLOYMENT.md` and `docs/SECURITY.md` are the operator references for the deployment and security areas.
