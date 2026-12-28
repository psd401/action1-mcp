---
type: integration
title: MCP hosts and protocol compatibility
description: How MCP hosts reach the Action1 server over the MCPB bundle, stdio or Streamable HTTP, how the server negotiates MCP protocol revisions, and which instructions, resources and prompts it exposes at initialize and afterwards.
tags: [mcp, protocol, mcpb, claude-desktop, stdio, streamable-http, initialize, resources, prompts, inspector]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:06:28.275Z
sources:
  - id: openwiki-source-a2371d6362e5db4bc834ad03
    resource: repo://CLAUDE.md
  - id: openwiki-source-7c12a98c532a43a9f1cbf745
    resource: repo://docs/adr/0001-mcp-sdk-version.md
  - id: openwiki-source-bb241754e70259fd67d23952
    resource: repo://docs/INSTALLATION.md
  - id: openwiki-source-f905f7f25219079618b8b843
    resource: repo://mcpb/manifest.json
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-ac8d06f2ac98e329dcb8cbc5
    resource: repo://scripts/inspector-smoke.sh
  - id: openwiki-source-572aa642182e0b284b77c050
    resource: repo://scripts/tools-list-snapshot.mjs
  - id: openwiki-source-2b68006c6421e01c95988dcc
    resource: repo://src/config.ts
  - id: openwiki-source-98396f2fbf8466b8b1bcb0a1
    resource: repo://src/http.ts
  - id: openwiki-source-d1fbef09192ffbab6eff0bc2
    resource: repo://src/index.ts
  - id: openwiki-source-a48aa494c09f7146771aa4d3
    resource: repo://src/prompts/index.ts
  - id: openwiki-source-19a209672808dbc8e8fb9bee
    resource: repo://src/resources/index.ts
  - id: openwiki-source-d9b845a7425932c3767a237e
    resource: repo://src/server.ts
  - id: openwiki-source-7a580268126b0612af1891da
    resource: repo://src/tools/destructiveGuard.ts
  - id: openwiki-source-03082e32a7adbf02f0dfa7e2
    resource: repo://src/tools/registry.ts
  - id: openwiki-source-bab14b910effc5d94cd79762
    resource: repo://tests/e2e/artifacts.test.ts
  - id: openwiki-source-1a467741627c212e121bc69c
    resource: repo://tests/integration/httpEntry.test.ts
  - id: openwiki-source-78b73033d743ff5c8487e123
    resource: repo://tests/integration/httpModernProtocol.test.ts
  - id: openwiki-source-15dcb7e6521f738fb41ae43d
    resource: repo://tests/integration/protocolVersions.test.ts
  - id: openwiki-source-9bffbb45fdd42ee59f1d17fa
    resource: repo://tests/integration/toolsListBaseline.test.ts
  - id: openwiki-source-1837295cfa40cea75f040e80
    resource: repo://tests/unit/mcpbManifest.test.ts
  - id: openwiki-source-ed56a1076506dd4ffb4274c0
    resource: repo://tests/unit/prompts.test.ts
  - id: openwiki-source-21e0395d38c4276a1d8937c6
    resource: repo://tests/unit/serverContract.test.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:06:28.275Z" }
---

# MCP hosts and protocol compatibility

This page describes the contract between an MCP host (a client application that starts or connects to the server) and this server. It covers the MCPB bundle that Claude Desktop installs, the MCP Inspector and generic stdio or HTTP clients, how the protocol revision is negotiated, what the server tells the host in `initialize`, and which resources and prompts the host can read or list.

For the transports themselves, see [Runtime and transports](../architecture/runtime-and-transports.md). For how tools are defined and paged, see [Tool surface](../domain/tool-surface.md). For guard behaviour, see [Destructive guard](../security/destructive-guard.md). For secret and deployment setup, see [Deployment and secrets](../operations/deployment-and-secrets.md).

## Summary

- The server runs one shared code path, `buildServer`, that creates an `McpServer` with the same tools, resources, prompts and instructions for every host.
- Hosts reach it in three ways: the MCPB bundle (Claude Desktop installs it, then runs it over stdio), a generic stdio client that starts `node dist/index.js` or the `action1-mcp` binary, or a generic HTTP client that POSTs to `/mcp`.
- The protocol revision is negotiated by the first message the client sends. 2025-era clients (`initialize`) and 2026-07-28 clients (`server/discover`) are both served.
- The server answers `initialize` with the revision the client asked for, the package version, and an instructions text whose destructive-guard section is rendered from the active flags.
- Hosts read four static `action1://` resources and three organization-scoped resource templates, and list six prompts. Prompts are workflow templates; they do not enforce anything.
- The repository's tests drive the protocol with SDK clients and raw JSON-RPC. No test runs a real host application.

## Ways a host connects

| Host or client path | Transport | Start point | What the repo verifies |
| --- | --- | --- | --- |
| MCPB bundle (Claude Desktop) | stdio | `mcpb/manifest.json` runs `node ${__dirname}/server/index.js` | Manifest mapping and a simulated start from `mcp_config` |
| Generic stdio client | stdio | `node dist/index.js` or the `action1-mcp` bin | Protocol tests over an in-memory transport |
| MCP Inspector | stdio | `bun run inspector` (pinned Inspector 2.12.0) | Smoke script, run by hand; see below |
| Generic HTTP client | Streamable HTTP | `action1-mcp --http`, `POST /mcp` with a bearer token | Protocol tests against a listening app |

The documentation in `docs/INSTALLATION.md` also describes Claude Code, Cursor and Claude.ai (through a custom connector that points at the HTTP endpoint). Those are documented setup routes. The repository has no test that runs any of those host applications, so this page does not claim host-specific behaviour beyond the protocol paths listed above.

## SDK packages and dependency ranges

The runtime and test packages are declared in `package.json` and are the current source for these ranges:

- `@modelcontextprotocol/server` `^2.4.0`: `McpServer`, `serveStdio` and `createMcpHandler`, which serve both protocol eras (see below).
- `@modelcontextprotocol/node` `^2.1.2`: the Node Streamable HTTP transport used by `src/http.ts`.
- `zod` `^4.6.7`: tool, resource and prompt input schemas. `overrides` pins the same range.
- `express` `^4.22.3`: the HTTP application. It stays on Express 4 with `@types/express` 4, as ADR 0001 records.
- `@modelcontextprotocol/client` `^2.4.0` (dev dependency): the SDK client that the protocol tests use.

These packages replace `@modelcontextprotocol/sdk` 1.x, which v0.5.0 pinned. ADR 0001 records that migration. The `engines.node` floor is `>=22.12`, and the MCPB manifest declares the same range.

## MCPB bundle for Claude Desktop

`mcpb/manifest.json` is the contract between Claude Desktop's install wizard and the server. The manifest declares:

- `server.type` `node`, with `entry_point` `server/index.js`, and `mcp_config` that starts `node` on that file.
- Five `user_config` fields: the Action1 API base URL (with a European default), the default organization ID, the API client ID, the API client secret (both marked sensitive), and `allow_destructive`, a boolean that defaults to `false`.
- Five environment variables in `mcp_config.env`, each filled from exactly one `${user_config.<field>}` reference. These are `ACTION1_BASE_URL`, `ACTION1_ORG_ID`, `ACTION1_CLIENT_ID`, `ACTION1_CLIENT_SECRET` and `ACTION1_ALLOW_DESTRUCTIVE`.
- `compatibility.runtimes.node` set to `>=22.12`, the same range as `engines.node` in `package.json`.

The manifest does not expose the HTTP settings, the Keychain switch, or the account and enterprise switches. The manifest description says account operations stay disabled in this bundle. `tests/unit/mcpbManifest.test.ts` checks that every env var the bundle sets is one the server reads, that every required env var is mapped, that every `user_config` field is used, and that the Node range matches `package.json`.

`tests/e2e/artifacts.test.ts` resolves `mcp_config` the way Claude Desktop does, substitutes `${__dirname}` and the wizard answers, starts the unpacked bundle over stdio, and checks that the instructions include the destructive-guard text and that `tools/list` contains every baseline tool. This is a simulation with a stdio client on protocol revision 2025-06-18. It is not a run inside Claude Desktop.

### Agent-driven install from a checkout

`CLAUDE.md` is the setup route for an AI coding agent that the owner of a checkout asks to install the server into Claude Desktop. The MCPB path it defines is:

1. Check the prerequisites: Node 22.12 or newer, bun 1.3 or newer, and Claude Desktop already installed. Anything missing is raised with the user, not installed by the agent.
2. Build the bundle from this checkout with `bun install --frozen-lockfile` and `bun run build:mcpb`. The build writes `dist/action1-mcp-<version>.mcpb`.
3. The user installs that file through Claude Desktop's install wizard: double-click it, drag it onto the Claude Desktop window, or pick it in Settings > Extensions > Install from file. The wizard asks for the `user_config` fields above.
4. After a restart, the user verifies the install with a read-only call.

Two sources are out of bounds for this path. The agent does not install the upstream npm package, and it does not download upstream release `.mcpb` bundles, because neither is vetted for this deployment. Credentials go into the wizard only, never into the chat, and the agent does not read, store or repeat them.

The agent does not edit `claude_desktop_config.json` for this path. The manual host-config route is documented separately in `docs/INSTALLATION.md`.

## Inspector and generic clients

`package.json` defines `bun run inspector`, which runs `@modelcontextprotocol/inspector@2.12.0` with `ACTION1_KEYCHAIN=true` against `node dist/index.js`. The version is pinned in the script and must be named wherever the Inspector is invoked.

`scripts/inspector-smoke.sh` is a manual check run through the Inspector CLI. It calls read-only tools and destructive tools with `dry_run=true` against a real Action1 instance, and reports schema validation failures. The script requires macOS and credentials in the login Keychain, so it is not part of the automated test run.

A generic stdio client needs no special setup beyond the environment variables. A generic HTTP client needs the `POST /mcp` endpoint, the bearer token when one is configured, and a `Host` header that the server accepts. The HTTP side is covered in [Runtime and transports](../architecture/runtime-and-transports.md).

## Protocol-version handling

### stdio

`startStdio` in `src/index.ts` loads the configuration once, creates one `Action1Client`, and calls `serveStdio` with `legacy: "serve"`. The SDK chooses the protocol era from the client's first message:

- An `initialize` request pins the connection to a 2025-era server instance. Tests cover 2025-06-18 and 2025-11-25.
- A 2026-07-28 opening (`server/discover`, with the per-request envelope) gets a modern-era instance.

Both instances come from the same `buildServer` factory and share the one `Action1Client`, so they share one OAuth token cache.

### Streamable HTTP

Every request to `POST /mcp` passes the same checks before the protocol layer runs. The order matters for a host, because a rejected request never reaches the MCP handler:

```mermaid
sequenceDiagram
  participant Host as MCP client
  participant Pipe as POST mcp pipeline
  participant Legacy as 2025 stateless transport
  participant Modern as 2026-07-28 handler
  Host->>Pipe: POST JSON-RPC request
  Pipe->>Pipe: rate limit, then Host and Origin check
  Pipe->>Pipe: bearer token check
  Pipe->>Pipe: parse JSON body up to 1 MB
  alt isLegacyRequest is true
    Pipe->>Legacy: new McpServer per request
    Legacy-->>Host: JSON response with the requested revision
  else 2026-07-28 request
    Pipe->>Modern: envelope with caller in authInfo
    Modern-->>Host: response
  end
```

Caption: order of the HTTP checks and the split between the 2025 stateless path and the 2026-07-28 path, as implemented in `src/http.ts`.

For 2025-era requests the server creates a new `McpServer` per request and a `NodeStreamableHTTPServerTransport` with `sessionIdGenerator: undefined` and `enableJsonResponse: true`. The server is stateless: there is no session ID, no SSE stream opened by `GET`, and no session to end with `DELETE`. `GET` and `DELETE` on `/mcp` return `405` with `Allow: POST`. Each per-request server shares the one `Action1Client`, so the OAuth token cache is reused across requests.

Requests that are not 2025-era go to `createMcpHandler` with `legacy: "reject"`. The caller identity for the audit log reaches the modern handler through `authInfo.extra`.

### Revisions the repository exercises

| Revision | Path | Evidence |
| --- | --- | --- |
| 2025-06-18 | stdio | `initialize` returns the same revision, and `tools/list` is served |
| 2025-11-25 | stdio | Same as above |
| 2025-11-25 | HTTP | `initialize` returns the same revision as JSON |
| 2026-07-28 | stdio and HTTP | An SDK client pinned to 2026-07-28 lists tools and runs a call |

ADR 0001 says the SDK v2 server also lists 2025-03-26, 2024-11-05 and 2024-10-07 as supported. The repository's tests do not initialize with those revisions, so this page does not claim tested behaviour for them. The ADR's wording is the only source for them.

## Server instructions at initialize

`buildServer` passes `serverInstructions(cfg)` as the `instructions` option of the `McpServer`, so the text is returned in the `initialize` result. The text is built per process from the loaded configuration. It has these sections, in order:

- **Tool selection**: prefer `action1_run_script` for scripts, use endpoint IDs or an `EndpointGroup` target for fleet-wide actions, use `action1_execute_and_wait` for long-running actions, and expect unknown arguments to be rejected.
- **Pagination**: every list tool with a `cursor` returns `count`, `has_more` and `next_cursor`. A host must keep calling with `cursor` while `has_more` is true.
- **Aggregations**: use the `*_summary` tools for counts instead of paginating.
- **Connectivity**: check `connectivity.online` before destructive operations, because `status` alone can show `Connected` for a stale endpoint.
- **Destructive guard**: rendered by `guardInstructions` from the active policy. It states the dry-run default, whether execution is enabled, whether `confirm` is required, and whether account operations are enabled.
- **Organizations**: added only when `ACTION1_ALLOWED_ORG_IDS` is non-empty. It states the allowlist and whether changes that are not bound to one organization are allowed.

The guard section is generated from the same policy that the guard enforces. `tests/unit/serverContract.test.ts` checks, for all eight combinations of the three guard flags, that the instructions contain the sentence matching the guard's actual behaviour. The same test checks that `getInstructions()` on a connected client contains `## Destructive guard`.

The server reports the `package.json` version in `initialize` and declares no `logging` capability. Logs go to stderr as JSON lines, and `serverContract.test.ts` asserts that `getServerCapabilities().logging` is undefined.

## Resources exposed to hosts

`registerResources` in `src/resources/index.ts` registers seven resources.

Four static resources:

- `action1://me`: the authenticated API identity (`GET /me`), useful as a startup probe for roles and permissions.
- `action1://orgs`: the organizations the API key can access.
- `action1://templates`: the action template catalog with parameter shapes.
- `action1://reports`: the report catalog.

Three resource templates, each with the `{orgId}` parameter:

- `action1://endpoints/{orgId}`: managed endpoints for one organization.
- `action1://vulnerabilities/{orgId}`: the CVE rollup for one organization. It can return 403 if the role lacks view permission for vulnerabilities.
- `action1://groups/{orgId}`: endpoint groups for one organization.

The template value `default`, or an empty value, resolves to `ACTION1_ORG_ID`. Every explicit organization ID goes through `resolveOrgId`, so the allowlist applies to resource reads as it does to tools.

Resource payloads go through `cleanResource` before they are returned. Credential-shaped keys are always removed, and personal data is redacted when `ACTION1_REDACT_PII` is on. Lists go through `capItemList`. When items are dropped, the payload carries `truncated` and `note` fields that name the paginated tool to use instead.

`safeResourceRead` converts failures into JSON-RPC errors rather than returning content. An upstream 404 becomes `ResourceNotFoundError`. Any other failure becomes an `InternalError` (-32603) whose `data` carries the upstream status and a hint when one exists. The `resources/read` handler runs inside a request context, but it does not write the `tool_call` audit event that tools write.

## Prompts exposed to hosts

`registerPrompts` in `src/prompts/index.ts` registers six prompts. A host shows them as user-triggered slash commands. They are:

- `patch-windows-fleet` (argument `group_query`): resolve a group, list missing updates, preview a deploy, then wait for an explicit go.
- `audit-vulnerabilities` (optional `top_n`): summarise the worst CVEs and propose remediation without deploying.
- `triage-offline-endpoints` (optional `stale_minutes`): list endpoints whose status or `last_seen` suggests they are offline.
- `run-script-fleetwide` (arguments `group_query` and `script_text`): validate a read-only script, preview it on a group, then run it after approval.
- `software-inventory-sweep` (argument `software_name`): find endpoints with a given installed package.
- `check-my-permissions` (no arguments): read `action1://me` and list the tool families that a missing permission would block.

Each prompt returns one user message. The message gives the workflow steps first and puts user arguments in a `<<<USER INPUT BEGIN>>>` / `<<<USER INPUT END>>>` block after them. Arguments are capped at 512 characters, and `script_text` at 8 KB. Before interpolation, `escapePromptInput` breaks runs of three or more backticks and the delimiter text with zero-width spaces, and it flags text that looks like a prior-instruction override.

The prompts tell the model to preview first and to wait for approval. The prompts do not enforce that order. The enforcement is in the tool guard: a call that does not pass `dry_run: false` and, when required, `confirm: "YES"` returns a preview. See [Destructive guard](../security/destructive-guard.md).

`tests/unit/prompts.test.ts` checks that each prompt has a title and description and that the documented argument names exist. `tests/integration/toolsListBaseline.test.ts` checks the prompt names and arguments against the baseline snapshot.

## Protocol surface compatibility

`scripts/tools-list-snapshot.mjs` starts the built server over stdio, using raw newline-delimited JSON-RPC and the protocol version `2025-06-18` by default. It records the tools, their input property names, required lists, annotations and output-schema presence, plus the resources, resource templates and prompts with their arguments.

`tests/integration/toolsListBaseline.test.ts` compares the live server with the committed v0.5.0 baseline. It fails on a removed tool, input property, resource, template or prompt argument, a new required input or prompt argument, a changed baseline annotation, or a dropped output schema. Additions pass. ADR 0001 records this as the guard for existing consumers, such as gateways that call tools by name.

Tool inputs are strict. `applyToolPolicy` makes every object input schema strict, so an unknown or misspelled argument is a validation error rather than a silent drop. `MAX_TOOL_INPUT_ELEMENTS` (100,000 array elements plus object members) caps the size of a `tools/call` argument payload, because the SDK applies its input-size protection only when a cap is configured.

## Failure modes a host sees

- **Missing HTTP token**: the HTTP app refuses to start unless `MCP_HTTP_TOKEN` is set or `MCP_HTTP_ALLOW_NO_AUTH=true` is set on a loopback bind. A host therefore never reaches an unauthenticated HTTP server by accident.
- **Wrong bearer token**: `POST /mcp` returns `401` before the body is parsed. The HTTP protocol test covers a 2026-07-28 client with the wrong token.
- **Rejected Host or Origin**: `403`, before authentication. This is the DNS-rebinding check.
- **Rate limit**: `429` with `Retry-After`, before the host and bearer checks.
- **Oversized body**: `413` with a JSON-RPC error, and invalid JSON returns `400` with JSON-RPC parse error code `-32700`.
- **Resource read failure**: a JSON-RPC error, not successful content (see above).

## Tests that matter for this page

- `tests/integration/protocolVersions.test.ts`: `initialize` on stdio with 2025-06-18 and 2025-11-25, and a 2026-07-28 client that lists tools and runs a dry-run tool call with stdio caller identity.
- `tests/integration/httpModernProtocol.test.ts`: the same on HTTP, including the caller user agent and the wrong-token rejection.
- `tests/integration/httpEntry.test.ts`: `initialize` over HTTP returns JSON with the requested revision, and `tools/list` is served statelessly.
- `tests/unit/serverContract.test.ts`: instructions and start-up warning against the guard for each flag combination, the package version, and no logging capability.
- `tests/unit/mcpbManifest.test.ts` and `tests/e2e/artifacts.test.ts`: the bundle mapping and the simulated start.
- `tests/integration/toolsListBaseline.test.ts`: the compatibility baseline.
- `tests/unit/prompts.test.ts`: prompt registration and metadata.
