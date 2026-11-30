---
type: Architecture
title: Runtime, transports and request context
description: How action1-mcp starts (stdio or stateless Streamable HTTP), the HTTP middleware chain and its startup refusals, the registration policy installed by buildServer, and the per-call request context that ties logs, guard decisions and audit events together.
tags: [runtime, http, stdio, transport, lifecycle]
openwiki:
  roles: [architecture, operations]
  change_kinds: [lifecycle, transport, public-api]
  source_paths: [src/index.ts, src/http.ts, src/server.ts, src/tools/registry.ts, src/utils/requestContext.ts, src/utils/bearerAuth.ts]
  symbols: [parseArgs, startStdio, createHttpApp, assertHttpStartupConfig, buildServer, serverInstructions, applyToolPolicy, instrumentToolCalls, toolSelected, runWithRequestContext]
  test_paths: [tests/unit/cli.test.ts, tests/integration/httpTransport.test.ts, tests/integration/httpEntry.test.ts, tests/integration/httpModernProtocol.test.ts, tests/integration/protocolVersions.test.ts, tests/integration/readiness.test.ts, tests/unit/bearerAuth.test.ts, tests/integration/toolInputLimit.test.ts]
  invariants: ["--http refuses to start without MCP_HTTP_TOKEN unless MCP_HTTP_ALLOW_NO_AUTH=true on a loopback bind.", "applyToolPolicy and instrumentToolCalls run before the first registerTool call.", "GET and DELETE on /mcp answer 405; there are no sessions."]
  validation_commands: ["bunx vitest run tests/integration/httpTransport.test.ts tests/unit/cli.test.ts --reporter=dot"]
verified:
  - by: openwiki/0.7.2
    at: 2026-11-30T08:07:29.008Z
sources:
  - id: openwiki-source-8038dca02791074513aa5725
    resource: repo://BACKLOG.md
  - id: openwiki-source-d0bfd0e4d6ac584f07a921a0
    resource: repo://docs/adr/0004-stateless-http-transport.md
  - id: openwiki-source-1bed0292ee828a19c8d44595
    resource: repo://src/client/action1Client.ts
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
  - id: openwiki-source-03082e32a7adbf02f0dfa7e2
    resource: repo://src/tools/registry.ts
  - id: openwiki-source-a123591e3c2028ab6e2ba57a
    resource: repo://src/utils/audit.ts
  - id: openwiki-source-3530a55b98bdac7af51e71b9
    resource: repo://src/utils/bearerAuth.ts
  - id: openwiki-source-802ad581431769e819a08862
    resource: repo://src/utils/logger.ts
  - id: openwiki-source-58b1230447380f8d66177c3f
    resource: repo://src/utils/requestContext.ts
  - id: openwiki-source-e1b24eb187b038ded1ff6357
    resource: repo://tests/integration/cancellation.test.ts
  - id: openwiki-source-bd86cc307c6b1840ac06b67d
    resource: repo://tests/integration/httpTransport.test.ts
generated: { by: "openwiki/0.7.2", at: "2026-11-30T08:07:29.008Z" }
---

# Runtime, transports and request context

Use this page when changing process startup, the HTTP endpoint, how servers are built per connection, or anything that reads the per-call request context. Overview: [Architecture overview](overview.md). Settings are described in [Configuration](configuration.md).

## Entry point (`src/index.ts`)

- `parseArgs` accepts only `--http`, `--stdio`, `--port`, `--host`, `--help`/`-h`, `--version`; anything else throws `UsageError` (exit code 2). `helpText()` renders the environment section from `ENV_VARS` in `src/config.ts`, so help can never drift from the schema.
- Default is **stdio**: `startStdio()` calls `serveStdio(() => buildServer(client, { config }).server, { legacy: "serve" })`. One `Action1Client` is shared; the SDK decides the protocol era from the first message (`initialize` -> 2025-era, `server/discover` -> 2026-07-28 era), both from the same factory. SIGINT/SIGTERM exit 0.
- `--http` merges CLI `--port/--host` over `loadConfig().http`, builds `createHttpApp(cfg)`, listens, and on a signal closes the server with a 25 s hard exit.
- Failures: `ConfigError` prints one `action1-mcp: <issue>` line per problem then a JSON `fatal` log, exit 1, no stack trace. Uncaught exceptions and rejections write one JSON line (`logFatal`) first. `isEntryPoint` resolves symlinks (npm bin, macOS `/var` links) so tests can import the module without starting it (`tests/integration/binSymlink.test.ts`).
- Stdout is reserved for MCP; all logs go to stderr as JSON lines ([Redaction and audit](../security/redaction-and-audit.md)).

## HTTP transport (`src/http.ts`)

`createHttpApp(cfg, deps)` is pure (no listen, no signal handlers) so tests run the production middleware chain. `deps` can inject `client`, `serverFactory` and `rateLimit`. The stateless design (a fresh server per POST, no sessions, token and Host/Origin checks always on) is recorded in [ADR 0004](../../docs/adr/0004-stateless-http-transport.md); this page describes what the code does today, and the ADR agrees with it.

```mermaid
sequenceDiagram
  participant C as MCP client
  participant X as Express app
  participant S as buildServer (per request)
  participant A as Action1Client (shared)
  C->>X: POST /mcp
  X->>X: rateLimit (per IP, 60 per 60 s)
  X->>X: checkHostAndOrigin (403)
  X->>X: requireBearer (401, constant-time)
  X->>X: express.json limit 1 MB (400/413)
  alt isLegacyRequest = false (2026-07-28)
    X->>S: createMcpHandler, caller via authInfo.extra
  else 2025-era
    X->>S: new server + NodeStreamableHTTPServerTransport (stateless, JSON responses)
  end
  S->>A: tool handlers share one client and token cache
  S-->>C: JSON-RPC response
```

*Caption: order is deliberate; the rate limit runs before Host/Origin and Bearer so token guesses are throttled, and the body is parsed only after all checks pass.*

- **Startup refusals** (`assertHttpStartupConfig`, throws `ConfigError`, and runs first inside `createHttpApp`, so no misconfigured app is ever built): no token and no `MCP_HTTP_ALLOW_NO_AUTH`; allow-no-auth on a non-loopback bind; wildcard bind (`0.0.0.0`, `::`) with empty `MCP_HTTP_ALLOWED_HOSTS`. Without a token but with the opt-out, a `http_auth_disabled` warning is logged.
- **Allowed Host names** = loopback names + normalised bind host (unless wildcard) + `MCP_HTTP_ALLOWED_HOSTS`; ports are ignored (`normaliseHostname`). A present `Origin` must be loopback or in `MCP_HTTP_ALLOWED_ORIGINS`.
- **Rejection audit lines** (`http_rate_limited`, `http_host_rejected`, `http_origin_rejected`, `http_auth_failed`) go through `log.audit` once per event/reason/peer per 60 s with a `suppressed_since_last` counter. Rate-limit and rejection maps are bounded at 10 000 entries (oldest evicted); `tests/performance/boundedState.test.ts` covers eviction.
- **Probes**: `GET /healthz` (liveness) and `GET /readyz` (config loads and `client.tokens.state()` is not `failing`; 200/503). Both are registered before the `/mcp` middleware, so they answer outside the rate limit, the Host/Origin check and the Bearer check, and reveal only version and token state (known exposure, see [Backlog](../quickstart.md#backlog)).
- `GET`/`DELETE` `/mcp` -> 405 with `Allow: POST`. They pass the rate limit and the Host/Origin check but never reach the Bearer check, which is attached to POST only. Error handler maps body-parser failures to JSON-RPC -32700/-32600 without echoing internals; any other error becomes a generic 500 with a correlation id.
- `callerOf(req)` builds a `CallerIdentity` (`transport: "http"`, peer IP honouring `TRUST_PROXY`, truncated user agent, `token_id` = SHA-256 prefix from `tokenId`, never the token) that flows to every `tool_call` and audit line.
- Cancellation: closing the HTTP request cancels the running call; a separate `notifications/cancelled` request does not reach it on the stateless path (documented decision in `BACKLOG.md`, FAQ).

## Registration policy and request context

`buildServer(existingClient?, { config, caller })` in `src/server.ts`:

1. Creates `McpServer` with `maxToolInputElements: MAX_TOOL_INPUT_ELEMENTS` (100 000, advisory GHSA-46jr-4wx8-v453) and `serverInstructions(cfg)`; the guard section is rendered from the guard policy ([Destructive guard](../security/destructive-guard.md)).
2. Calls `applyToolPolicy` then `instrumentToolCalls` (`src/tools/registry.ts`) **before** any registration. They monkey-patch `server.registerTool` and the SDK's `setRequestHandler`: toolsets (`all` | `read` | `curated`, intersection) decide which tools register at all (`toolSelected`); every `z.ZodObject` input becomes `.strict()`; `tools/call` and `resources/read` handlers run inside `runWithRequestContext`, and `tools/call` ends with one `tool_call` event (`outcome` = `ok` | `error` | `dry_run` | `refused`, `duration_ms`, `attempts`, `upstream_status`, `org`, `caller`).
3. Registers modules in a fixed order: orgs, endpoints, templates, automations, execution, results, workflows, generated, wrappers, groups, raw, resources, prompts.
4. Logs `guard_config` (and `auto_confirm_enabled` warning) once per process.

`RequestContext` (`src/utils/requestContext.ts`, `AsyncLocalStorage`) carries `requestId`, `tool`, `attempts`, `upstreamStatus`, `orgId`, `guard`, `signal`, `caller` and `approvedExecution`. The client increments `attempts` and records `upstreamStatus` for every HTTP exchange, `resolveOrgId` sets `orgId`, and the guard sets `guard` and `approvedExecution` when it lets a call through. `noteExecutionSent` reads that approval right before each state-changing request leaves the server, sets `guard` to `executed` and writes the `destructive_executed` event; when the guard runs with no context (scripts and tests), it writes that event itself. The logger adds `request_id` to every line written during a call. Code outside a tool call sees `undefined`; do not assume a context exists.

## Change guidance

- **Invariants**: registration order (policy before tools); one `buildServer` per HTTP request; `buildServer({config})` only partly honours the injected config (guard, org scope and PII masking read `loadConfig()`), so tests set env and call `resetConfigCache()`.
- **New CLI flag**: edit `parseArgs`, `helpText` and `tests/unit/cli.test.ts`; env settings instead belong in `EnvSchema` + `ENV_VARS` ([Configuration](configuration.md)).
- **New middleware or rejection**: keep the order above, log through `logRejection`, extend `tests/integration/httpTransport.test.ts`; coverage floors for `src/http.ts` are enforced in `vitest.config.ts`.
- **Protocol era behaviour**: `tests/integration/protocolVersions.test.ts` (2025-06-18, 2025-11-25) and `httpModernProtocol.test.ts` (2026-07-28).
- Expensive and conditional: `bun run test:coverage` only when touching `src/http.ts`; `bun run test:e2e` only when the built entry (`dist/index.js`) or bundle start changes.
