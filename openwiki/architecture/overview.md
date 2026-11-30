---
type: Architecture Overview
title: Architecture overview
description: How the action1-mcp server is layered, from process entry points and transports through tool registration, the guarded Action1 REST client, and the generated versus curated tool surface, with the request lifecycle ordering that matters.
tags: [architecture, mcp, action1]
openwiki:
  roles: [architecture]
  change_kinds: [lifecycle, registration]
  source_paths: [src/index.ts, src/server.ts, src/http.ts, src/config.ts, src/tools/registry.ts, src/tools/destructiveGuard.ts, src/tools/startAction.ts, src/utils/requestContext.ts, src/client/action1Client.ts]
  symbols: [buildServer, createHttpApp, applyToolPolicy, instrumentToolCalls, checkDestructiveGuard, runDestructive, startAction, Action1Client]
  test_paths: [tests/integration/server.test.ts, tests/unit/serverContract.test.ts, tests/integration/actionParams.test.ts, tests/integration/auditTrail.test.ts]
  validation_commands: [bunx vitest run tests/integration/server.test.ts --reporter=dot]
verified:
  - by: openwiki/0.7.2
    at: 2026-11-30T08:07:29.008Z
sources:
  - id: openwiki-source-94752f20439543d99bd6c857
    resource: repo://docs/adr/0003-destructive-guard.md
  - id: openwiki-source-d0bfd0e4d6ac584f07a921a0
    resource: repo://docs/adr/0004-stateless-http-transport.md
  - id: openwiki-source-ad966d6b0a022a609a8c370f
    resource: repo://docs/adr/README.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-1bed0292ee828a19c8d44595
    resource: repo://src/client/action1Client.ts
  - id: openwiki-source-0087b1041f7164c7f30b3399
    resource: repo://src/client/auth.ts
  - id: openwiki-source-2b68006c6421e01c95988dcc
    resource: repo://src/config.ts
  - id: openwiki-source-98396f2fbf8466b8b1bcb0a1
    resource: repo://src/http.ts
  - id: openwiki-source-d1fbef09192ffbab6eff0bc2
    resource: repo://src/index.ts
  - id: openwiki-source-d9b845a7425932c3767a237e
    resource: repo://src/server.ts
  - id: openwiki-source-7a580268126b0612af1891da
    resource: repo://src/tools/destructiveGuard.ts
  - id: openwiki-source-3868e73bbe88ea64abc33344
    resource: repo://src/tools/execution.ts
  - id: openwiki-source-431e7862365c20ef4dc94c0f
    resource: repo://src/tools/helpers.ts
  - id: openwiki-source-03082e32a7adbf02f0dfa7e2
    resource: repo://src/tools/registry.ts
  - id: openwiki-source-921ee6d6cbca27cd392ff6ff
    resource: repo://src/tools/startAction.ts
  - id: openwiki-source-a123591e3c2028ab6e2ba57a
    resource: repo://src/utils/audit.ts
  - id: openwiki-source-58b1230447380f8d66177c3f
    resource: repo://src/utils/requestContext.ts
  - id: openwiki-source-fbadcd8591b65031efaaedce
    resource: repo://vitest.config.ts
generated: { by: "openwiki/0.7.2", at: "2026-11-30T08:07:29.008Z" }
---

# Architecture overview

`action1-mcp` is an unofficial Model Context Protocol (MCP) server for the Action1 RMM REST API (package `action1-mcp-server`, TypeScript, ESM, Node >= 22.12, bun as package manager). It turns the Action1 API into `action1_*` MCP tools, a few `action1://` resources and slash prompts, and wraps every state-changing call in a server-side guard. Because it can run scripts on every managed endpoint, most design decisions trade convenience for containment.

## Layers

```mermaid
flowchart TD
  subgraph Entry["Process entry (src/index.ts)"]
    CLI["parseArgs / helpText / main"]
  end
  subgraph Transports
    STDIO["serveStdio (default)"]
    HTTP["createHttpApp: POST /mcp (--http)"]
  end
  CLI --> STDIO
  CLI --> HTTP
  STDIO --> BS["buildServer (src/server.ts)"]
  HTTP --> BS
  BS --> POL["applyToolPolicy + instrumentToolCalls (src/tools/registry.ts)"]
  BS --> TOOLS["register* tool modules, resources, prompts"]
  TOOLS --> GUARD["checkDestructiveGuard / runDestructive"]
  TOOLS --> CLIENT["Action1Client.request / paginate"]
  GUARD --> CLIENT
  CLIENT --> TOK["TokenProvider (OAuth2 client credentials)"]
  CLIENT --> API[("Action1 REST API (ACTION1_BASE_URL)")]
  CFG["loadConfig (src/config.ts)"] -.-> BS
  CFG -.-> GUARD
  CFG -.-> CLIENT
```

*Caption: one `buildServer` factory feeds both transports; every tool reaches Action1 only through `Action1Client`, and every mutation passes the guard first.*

| Layer | Responsibility | Canonical page |
|---|---|---|
| Entry and transports | CLI flags, stdio vs stateless Streamable HTTP, shutdown, readiness | [Runtime and transports](runtime-and-transports.md) |
| Configuration | One validated, cached env schema; optional macOS Keychain source | [Configuration](configuration.md) |
| Registration policy | Toolset filter, strict inputs, per-call context and `tool_call` log line | [Runtime and transports](runtime-and-transports.md#registration-policy-and-request-context) |
| Upstream client | Token cache, retry rules per HTTP method, path safety, redirects, timeouts | [Action1 client](action1-client.md) |
| Tool surface | Curated, wrapper and generated tools, resources, prompts | [Tool surface](../domain/tool-surface.md) |
| Safety | Destructive guard, org allowlist, redaction, audit log | [Destructive guard](../security/destructive-guard.md), [Redaction and audit](../security/redaction-and-audit.md) |
| Output shaping | Size budgets, cursors, Markdown tables, compaction | [Output shaping and pagination](../domain/output-and-pagination.md) |
| Code generation | Vendored OpenAPI spec to `src/tools/generated/index.ts` | [Codegen and spec](../workflows/codegen-and-spec.md) |

`src/index.ts` is the only process entry point. `main()` parses the CLI: `--http` starts `runHttp`, which listens on the configured host and port and serves `POST /mcp`; otherwise `runStdio` starts `serveStdio`. Both paths build their servers through `buildServer`. Process-level failures are written as one JSON log line before exit: usage errors exit with code 2, configuration errors exit with code 1 without a stack trace, and uncaught exceptions or unhandled rejections are logged and exit with code 1. On SIGTERM or SIGINT the stdio path exits at once, while the HTTP path stops accepting connections, lets in-flight requests settle and force-exits after 25 seconds.

## Request lifecycle (ordering that matters)

```mermaid
sequenceDiagram
  participant C as MCP client
  participant X as HTTP pipeline
  participant W as tools/call wrapper
  participant H as Tool handler
  participant G as Destructive guard
  participant A as Action1Client
  participant API as Action1 API
  C->>X: tools/call (HTTP only)
  X->>W: rate limit, Host and Origin, Bearer, JSON body
  W->>H: new request context, strict input check, handler
  H->>H: resolveOrgId
  H->>G: mutations only: runDestructive
  alt preview or refusal
    G-->>H: dry_run preview or error result
  else approved
    G-->>H: perform the call
    H->>A: request
    A->>API: bearer token, then the request
    API-->>A: response
    A-->>H: parsed result
  end
  H-->>W: jsonResult or pagedListResult
  W-->>C: result, plus one tool_call log line
```

*Caption: a `tools/call` on stdio skips the HTTP pipeline; reads go straight from the handler to `Action1Client`; some handlers do read-only lookups before the guard, as described in step 4.*

1. **Transport.** On stdio, `serveStdio` hands the request to the server. Over HTTP, `POST /mcp` runs in this order: rate limit (per remote IP, 60 requests per 60-second window by default), then Host and Origin checks, then Bearer token comparison, then JSON body parsing (1 MB limit). Each step runs only if the previous one passed. See [Runtime and transports](runtime-and-transports.md).
2. **Wrapper installed first.** `buildServer` installs `applyToolPolicy` and `instrumentToolCalls` before the first `registerTool` call, and that ordering is what makes the policy apply to every tool. The toolset filter (`ACTION1_TOOLSETS`) decides at registration time whether a tool exists at all. The wrapped `tools/call` handler runs inside `runWithRequestContext`, which gives the call a request id, the MCP cancel signal and the caller identity. `resources/read` gets a request context too, but no `tool_call` line.
3. **Input validation.** The SDK validates arguments against the tool's input schema. `applyToolPolicy` made every object schema `.strict()`, so an unknown or misspelled key is a validation error, not a silently dropped argument. The SDK also enforces the element cap `MAX_TOOL_INPUT_ELEMENTS` (100,000) set in `buildServer`.
4. **Handler: org, reads, then guard.** The handler calls `resolveOrgId`, which falls back to `ACTION1_ORG_ID`, enforces `ACTION1_ALLOWED_ORG_IDS` and records the org on the request context. Before the guard, some handlers perform read-only lookups: script tools detect the endpoint OS with a GET, and `startAction` checks action parameters for org-scoped action paths. So a `dry_run` preview of those tools can still reach Action1. For a mutation, `checkDestructiveGuard` first runs the organization scope check, which also applies to previews, and then the decision: `dry_run` defaults to true and returns a preview; otherwise the master switch, the account-operations switch and the per-call `confirm: "YES"` are checked in that order. A preview or refusal returns without calling the handler's `perform` function. If the configuration cannot be loaded, execution is refused (fail closed) while previews remain available.
5. **Approved mutation.** `startAction` runs an optional `beforePost` hook after the guard (for a reboot, the connectivity probe of a single endpoint), then sends the POST with `retry: false`, so a lost response cannot start the action twice. `Action1Client.request` obtains a token, writes the `destructive_executed` audit event immediately before the first send (never per retry, and never when a pre-flight check aborted the call), refuses redirects and is bounded by `ACTION1_REQUEST_TIMEOUT_MS` and the MCP cancel signal. Mutations are retried only on HTTP 429 or on network errors that happened before the request left the server.
6. **Result.** The result passes through `jsonResult` or `pagedListResult`, which always mask credential-shaped keys, mask personal data when `ACTION1_REDACT_PII` is on, and apply the size budget. The wrapper then writes exactly one `tool_call` line, at `warn` for error outcomes and `info` otherwise, whose outcome reports `dry_run`, `refused`, `ok` or `error` from the guard state on the request context.

## Key design decisions

- **Hybrid tool surface** (ADR 0002, accepted): hand-written tools for workflows with API quirks, generated tools for everything else, curated names always win. See [Tool surface](../domain/tool-surface.md) and [Codegen and spec](../workflows/codegen-and-spec.md).
- **Server-side guard** (ADR 0003, accepted): `confirm`/`dry_run` are model-set arguments; the boundaries that hold are the env switches, org allowlist, toolsets and the Action1 role.
- **Stateless HTTP** (ADR 0004, accepted): one `McpServer` per request because the SDK binds a server to one transport; one shared `Action1Client` keeps one token cache. `GET` and `DELETE` on `/mcp` answer 405.
- **MCP SDK v2 + zod 4** (ADR 0001, accepted): `@modelcontextprotocol/server`/`node` 2.x serve both the 2025-era protocol (`initialize`) and the 2026-07-28 era (`server/discover`) from the same factory.
- ADR sources live in `docs/adr/` (all four are accepted, see its README); other pre-existing docs (`docs/SECURITY.md`, `docs/USAGE.md`, `docs/DEPLOYMENT.md`, `docs/GOTCHAS.md`) are the human-facing references that this wiki links rather than copies.

## Where to start for a change

| Intent | Start | Then read |
|---|---|---|
| Add or change a tool | `src/tools/*.ts`, `src/server.ts` | [Tool surface](../domain/tool-surface.md), [Change recipes](../workflows/change-recipes.md) |
| Change how mutations are allowed | `src/tools/destructiveGuard.ts`, `src/tools/startAction.ts` | [Destructive guard](../security/destructive-guard.md) |
| Change HTTP exposure | `src/http.ts`, `src/config.ts` | [Runtime and transports](runtime-and-transports.md) |
| Change upstream calls | `src/client/action1Client.ts` | [Action1 client](action1-client.md) |

Tests live in four always-on suites (`tests/unit`, `tests/integration`, `tests/security`, `tests/performance`) plus an artifact suite (`tests/e2e`, run through `bun run test:e2e`); see [Testing](../testing/test-strategy.md). The ordering rules above are pinned by suites such as `tests/integration/actionParams.test.ts` (action parameters are checked before the guard) and `tests/integration/auditTrail.test.ts` (`destructive_executed` only for a request that is actually sent).
