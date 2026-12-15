---
type: operations-guide
title: Deployment, startup and secrets
description: How an operator starts action1-mcp over stdio or Streamable HTTP, which HTTP settings the server refuses at startup, how macOS Keychain-backed secrets are resolved, how the MCPB bundle runs, and what to check when startup fails.
tags: [deployment, startup, secrets, keychain, streamable-http, mcpb, operations]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-15T00:25:14.572Z
sources:
  - id: openwiki-source-f905f7f25219079618b8b843
    resource: repo://mcpb/manifest.json
  - id: openwiki-source-c171fe32fa91630ca72eff78
    resource: repo://scripts/keychain-store.sh
  - id: openwiki-source-0087b1041f7164c7f30b3399
    resource: repo://src/client/auth.ts
  - id: openwiki-source-2b68006c6421e01c95988dcc
    resource: repo://src/config.ts
  - id: openwiki-source-98396f2fbf8466b8b1bcb0a1
    resource: repo://src/http.ts
  - id: openwiki-source-d1fbef09192ffbab6eff0bc2
    resource: repo://src/index.ts
  - id: openwiki-source-26575b08947dd9e3faf7ec77
    resource: repo://src/keychain.ts
  - id: openwiki-source-3530a55b98bdac7af51e71b9
    resource: repo://src/utils/bearerAuth.ts
  - id: openwiki-source-1a467741627c212e121bc69c
    resource: repo://tests/integration/httpEntry.test.ts
  - id: openwiki-source-bd86cc307c6b1840ac06b67d
    resource: repo://tests/integration/httpTransport.test.ts
  - id: openwiki-source-429794c01beecc819418cc6f
    resource: repo://tests/unit/keychain.test.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-15T00:25:14.572Z" }
---

# Deployment, startup and secrets

This page explains what the server does when an operator starts it: which
transport the process uses, which settings it refuses, where secret values
come from, and how the MCPB bundle differs from a source build. It describes
the code paths. For the full install and hosting steps, use
[`docs/DEPLOYMENT.md`](../../docs/DEPLOYMENT.md) (hosting, systemd, reverse
proxy, rollback) and [`docs/INSTALLATION.md`](../../docs/INSTALLATION.md)
(source build, Keychain setup, MCP host wiring). Setting semantics live in
[Configuration](../architecture/configuration.md); the transport internals in
[Runtime and transports](../architecture/runtime-and-transports.md); guard
switches in [Destructive guard](../security/destructive-guard.md).

Secrets are named here by environment variable name only. Do not place a
credential value in a repository file, a wiki page, a command line or a chat.

## Startup decision flow

`src/index.ts` is the only process entry point. It parses arguments first,
then loads configuration, then either serves stdio or builds and listens on
the HTTP app. Refusals raised by the HTTP layer surface through the same
configuration error path as invalid settings.

```mermaid
flowchart TD
  A["node dist/index.js with arguments"] --> B["parseArgs: bad option, port or host exits 2"]
  B --> C{"--http given"}
  C -- no --> D["runStdio: loadConfig then serveStdio"]
  C -- yes --> E["runHttp: loadConfig then apply --host and --port"]
  E --> F["createHttpApp runs assertHttpStartupConfig"]
  F -- refusal --> G["one stderr line per issue then exit 1"]
  F -- ok --> H["app.listen on host and port"]
  D -- invalid config --> G
  E -- invalid config --> G
```

Caption: the stdio path never touches the HTTP checks; the HTTP path refuses
before any socket is opened.

Exit codes follow from the entry point: a usage error (unknown option, bad
`--port`, empty `--host`) exits 2; an invalid or missing configuration and
any other fatal error exit 1. `--help` and `--version` print and exit 0.

## Choosing a transport

| Mode | How it starts | Auth | Network |
|---|---|---|---|
| stdio (default) | `node dist/index.js` or `--stdio` | none; the host process owns the pipe | none |
| Streamable HTTP | `--http`, optionally `--host` and `--port` | Bearer token, subject to the refusal rules below | one listener, `POST /mcp` plus health endpoints |

`--host` and `--port` only take effect with `--http`; on the stdio path they
are parsed and then ignored. On the HTTP path a command-line value overrides
the `HOST` and `PORT` environment values. Defaults are `127.0.0.1` and `3000`.

On stdio, a termination signal (SIGTERM or SIGINT) exits with code 0. On HTTP
the server first stops accepting connections and lets in-flight requests
settle, then exits 0; if the close does not finish within 25 seconds the
process exits 1. There is no in-flight drain on stdio.

## HTTP startup refusals

`assertHttpStartupConfig` in `src/http.ts` is the only place that decides
whether HTTP settings may be served. `createHttpApp` calls it first, so an
app with unsafe settings cannot be built, and `runHttp` calls `app.listen`
only after that. The three refusals, in the order the code checks them:

1. **No token and no explicit opt-out.** If `MCP_HTTP_TOKEN` is absent and
   `MCP_HTTP_ALLOW_NO_AUTH` is not true, the server refuses. This applies on
   loopback too. The message names `MCP_HTTP_TOKEN` and the opt-out.
2. **Opt-out on a non-loopback bind.** `MCP_HTTP_ALLOW_NO_AUTH=true` with no
   token is accepted only when the bind host is `localhost`, `127.0.0.1` or
   `::1`. Any other bind address is refused.
3. **Wildcard bind without an allowlist.** A bind of `0.0.0.0` or `::` with an
   empty `MCP_HTTP_ALLOWED_HOSTS` is refused, even when a token is set,
   because the server cannot know the names clients use.

A token that is present but shorter than 16 characters fails earlier, during
configuration loading, because the schema checks the trimmed value. The
opt-out path logs an `http_auth_disabled` warning at startup and every
request is then accepted without a token.

Each refusal is raised as a configuration error with a single message line.
`src/index.ts` prints that line to stderr prefixed with `action1-mcp:`, writes
one `fatal` JSON log line, and exits 1 without a stack trace.

```mermaid
flowchart LR
  R["HTTP settings"] --> T{"token set"}
  T -- no and no opt-out --> X1["refuse: token required"]
  T -- no and opt-out --> L{"bind is loopback"}
  L -- no --> X2["refuse: opt-out only on loopback"]
  L -- yes --> W{"bind is wildcard and allowed hosts empty"}
  T -- yes --> W
  W -- yes --> X3["refuse: wildcard needs allowed hosts"]
  W -- no --> OK["app built and listening"]
```

Caption: the checks run in the order token, loopback, wildcard; a token alone
does not satisfy the wildcard rule.

## Request gates on the HTTP endpoint

Once listening, every `POST /mcp` passes these gates in order. The order is
deliberate: the rate limit runs before the Host, Origin and token checks, so
guessing tokens is throttled.

| Gate | Behaviour | Status on failure |
|---|---|---|
| Rate limit | Per peer IP, default 60 requests per 60-second window, in process memory | 429 with `Retry-After` |
| Host and Origin | `Host` must be loopback, the bind host (unless wildcard) or in `MCP_HTTP_ALLOWED_HOSTS`; an `Origin`, if sent, must match `MCP_HTTP_ALLOWED_ORIGINS` or be loopback | 403 |
| Bearer token | Only on `POST`; compared in constant time; missing and wrong tokens get different messages | 401 |
| JSON body | Parsed after the gates, limit 1 MB | 400 or 413 |
| MCP handler | Stateless; one MCP server per request, sharing one Action1 client | 500 with correlation id on internal error |

`GET` and `DELETE` on `/mcp` return 405 because no session or event stream
exists. Health endpoints sit outside the gates: `GET /healthz` reports
liveness only, and `GET /readyz` returns 503 when the configuration check or
the Action1 token state is failing. The configuration check reuses the cached
configuration, so it reflects what the process loaded at startup; a change to
the environment needs a restart. The token state is `not_acquired` until the
first tool call, then `cached` or `failing`.

The rate limit and the rejection audit lines are kept in process memory, so
each replica keeps its own buckets. Behind a reverse proxy, `TRUST_PROXY`
decides whether `req.ip` is the proxy or the forwarded client; the setting
belongs to the proxy guidance in `docs/DEPLOYMENT.md`.

## Secrets and the macOS Keychain

Secret values come from the process environment. On macOS, setting
`ACTION1_KEYCHAIN=true` adds the login Keychain as a second source for the
keys listed in `KEYCHAIN_KEYS` in `src/keychain.ts`: `ACTION1_BASE_URL`,
`ACTION1_ORG_ID`, `ACTION1_CLIENT_ID`, `ACTION1_CLIENT_SECRET` and
`MCP_HTTP_TOKEN`.

The resolution rules, as implemented in `loadConfig`:

- An environment value that is present and non-empty always wins. An empty
  value counts as unset, so it falls through to the Keychain.
- Only keys still unset after the environment are looked up.
- Each lookup runs `/usr/bin/security find-generic-password` with the service
  set to the environment variable name and the account set to the login user.
  The value is read from the child's stdout pipe, never placed on a command
  line, and the lookup has a 10-second timeout.
- A "not found" result leaves the key unset; the resulting message says the
  key is missing from both the environment and the Keychain.
- Any other failure (locked keychain, access denied, timeout) is a
  configuration issue. The lookup stops after the first such failure, so a
  locked keychain produces one error rather than one per key.
- `ACTION1_KEYCHAIN` set to true on a non-macOS platform is a configuration
  error. An invalid flag value stops startup before any lookup runs.

Error messages name the service and the exit status and never echo the
command's output. The unit tests check that a leaked-looking value written by
a stand-in `security` binary does not appear in any issue text.

Operators store values with `scripts/keychain-store.sh`, run in their own
terminal. The script refuses to run without a terminal, reads each value with
hidden input, refuses empty input, writes the items through `security -i`
over a pipe rather than argv, and then checks each item exists. Re-running it
replaces an item. Values in a checkout's `.env` file are not supported; the
installation guide forbids them.

Off macOS, the server reads the same environment variables directly. The
hosting guide describes a root-owned environment file outside the checkout
for a Linux service; see [`docs/DEPLOYMENT.md`](../../docs/DEPLOYMENT.md).

## MCPB bundle

`bun run build:mcpb` (see [Build, release and CI](../delivery/build-release-and-ci.md))
produces a `.mcpb` archive that Claude Desktop installs as an extension.
Its manifest, `mcpb/manifest.json`, defines how the bundle runs:

- The server entry is `server/index.js` started with `node` and no `--http`
  argument, so the bundle always runs over stdio.
- The install dialog asks for the region base URL and default organization ID
  (plain fields), then the client ID and client secret (both marked sensitive),
  and a checkbox that becomes `ACTION1_ALLOW_DESTRUCTIVE`.
- The manifest passes those values as environment variables to the process.
  It does not expose `ACTION1_KEYCHAIN`, the HTTP settings, the organization
  allowlist or the account-operations switch, so those stay at their defaults.
- The runtime floor declared in the manifest is Node 22.12.

The install steps are in [`docs/INSTALLATION.md`](../../docs/INSTALLATION.md)
(Claude Desktop, Option A) and [`docs/DEPLOYMENT.md`](../../docs/DEPLOYMENT.md)
(MCPB bundle). Because the bundle uses the host's environment rather than the
Keychain, the credentials live in Claude Desktop's extension settings.

## When startup fails

Check stderr first. The server prints one `action1-mcp:` line per problem
before the JSON `fatal` record. Common messages and where they come from:

| Message (abbreviated) | Meaning | Action |
|---|---|---|
| `<NAME> is not set.` / `<NAME> is invalid: ...` | Schema or required key problem; empty counts as unset | Fix the environment; see [Configuration](../architecture/configuration.md) |
| `... is not set in the environment or the macOS Keychain.` | `ACTION1_KEYCHAIN` is on and the key is in neither source | Store the item with the script in your own terminal |
| `Keychain lookup of <NAME> timed out` or `security exited <n>` | Keychain locked, access denied or prompt pending | Unlock the keychain, or store the item again |
| `Refusing to start: HTTP transport requires MCP_HTTP_TOKEN` | HTTP without token or opt-out | Set the token, or use the loopback-only opt-out for development |
| `... MCP_HTTP_ALLOW_NO_AUTH=true is only accepted on a loopback bind` | Opt-out on a routable address | Bind to loopback or set a token |
| `... binds to the wildcard address ... MCP_HTTP_ALLOWED_HOSTS is empty` | Wildcard bind with no allowlist | List the public hostnames, or bind to loopback behind a proxy |
| `Invalid --port`, `Unknown option` | Command-line usage error (exit 2) | Correct the arguments; see `--help` |

When the server starts but the host shows no tools, run the same command in a
terminal with the same environment and watch stderr. For HTTP, a `401` points
at the token header, a `403` at the Host or Origin allowlists. The symptom
tables are in [`docs/TROUBLESHOOTING.md`](../../docs/TROUBLESHOOTING.md).

For a running HTTP service, `curl` against `/healthz` confirms the process
answers, and `/readyz` shows the two checks. Neither endpoint calls Action1,
and neither reveals error details.

## Tests that pin this behaviour

- `tests/integration/httpTransport.test.ts` (`startup refusals`) builds the app
  in process and asserts each refusal, the opt-out warning and the Host
  rejection that follows from the allowlist.
- `tests/integration/httpEntry.test.ts` starts the real `--http` entry as a
  child process on an ephemeral loopback port and checks the 401 path and a
  stateless `initialize` and `tools/list`.
- `tests/unit/keychain.test.ts` covers byte-exact round trips on macOS, the
  timeout, error text that names keys but not output, and the rule that the
  environment wins over the Keychain.
- `tests/unit/bearerAuth.test.ts` pins the Bearer verdicts (missing, invalid,
  ok) including whitespace and array-valued headers.
