---
type: Architecture
title: Configuration and credentials
description: The validated environment schema (EnvSchema and loadConfig), the ENV_VARS documentation table that drives --help and .env.example, org resolution, strict flag parsing, the optional macOS Keychain source, the MCPB user_config mapping and the agent-driven setup rules in CLAUDE.md. Use it to change settings or to trace where credentials come from.
tags: [configuration, environment, keychain, mcpb, credentials, zod]
openwiki:
  roles: [architecture, operations]
  change_kinds: [configuration, public-api]
  source_paths: [src/config.ts, src/keychain.ts, .env.example, scripts/keychain-store.sh, mcpb/manifest.json, CLAUDE.md, docs/INSTALLATION.md]
  symbols: [EnvSchema, ENV_VARS, loadConfig, resetConfigCache, resolveOrgId, assertOrgAllowed, ConfigError, parseTrustProxy, readKeychainItem, KEYCHAIN_KEYS]
  test_paths: [tests/unit/config.test.ts, tests/unit/configEnv.test.ts, tests/unit/keychain.test.ts, tests/unit/keychainStore.test.ts, tests/unit/mcpbManifest.test.ts]
  invariants: ["Every env key must be documented in ENV_VARS (compile-time) and in .env.example (unit test, except the macOS-only ACTION1_KEYCHAIN).", "Empty env values count as unset.", "Flag values must be true/1/yes or false/0/no; anything else aborts startup."]
  validation_commands: ["bunx vitest run tests/unit/config.test.ts tests/unit/configEnv.test.ts tests/unit/keychain.test.ts --reporter=dot"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-21T08:06:30.340Z
sources:
  - id: openwiki-source-5f5b95b3d6a215fa02ceb945
    resource: repo://.env.example
  - id: openwiki-source-ea70eb6c045047448e446296
    resource: repo://.gitignore
  - id: openwiki-source-a2371d6362e5db4bc834ad03
    resource: repo://CLAUDE.md
  - id: openwiki-source-bb241754e70259fd67d23952
    resource: repo://docs/INSTALLATION.md
  - id: openwiki-source-3ec59b00d289a615f79b6f15
    resource: repo://docs/SECURITY.md
  - id: openwiki-source-f905f7f25219079618b8b843
    resource: repo://mcpb/manifest.json
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-c171fe32fa91630ca72eff78
    resource: repo://scripts/keychain-store.sh
  - id: openwiki-source-2b68006c6421e01c95988dcc
    resource: repo://src/config.ts
  - id: openwiki-source-98396f2fbf8466b8b1bcb0a1
    resource: repo://src/http.ts
  - id: openwiki-source-d1fbef09192ffbab6eff0bc2
    resource: repo://src/index.ts
  - id: openwiki-source-26575b08947dd9e3faf7ec77
    resource: repo://src/keychain.ts
  - id: openwiki-source-802ad581431769e819a08862
    resource: repo://src/utils/logger.ts
  - id: openwiki-source-d7a2ca5a48c55598974d441a
    resource: repo://tests/unit/config.test.ts
  - id: openwiki-source-db32390890dd8d598191b592
    resource: repo://tests/unit/configEnv.test.ts
  - id: openwiki-source-429794c01beecc819418cc6f
    resource: repo://tests/unit/keychain.test.ts
  - id: openwiki-source-1837295cfa40cea75f040e80
    resource: repo://tests/unit/mcpbManifest.test.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-21T08:06:30.340Z" }
---

# Configuration and credentials

All runtime settings come from environment variables. `loadConfig()` in `src/config.ts` parses and validates them once, caches the result as a typed `AppConfig`, and every reader goes through it: the destructive guard, the org scope, PII masking, the HTTP app and the Action1 client. Because they share one cached snapshot, they all see the same trimmed values. Tests call `resetConfigCache()` after changing `process.env`.

## Load sequence

```mermaid
flowchart TD
  A["process.env"] --> B["readEnv: trim values, drop empty ones"]
  B --> C{"ACTION1_KEYCHAIN is true?"}
  C -- "yes, on darwin" --> D["fill unset KEYCHAIN_KEYS from the Keychain"]
  C -- "yes, other platform" --> E["issue: Keychain only on macOS"]
  C -- "no" --> F["EnvSchema.safeParse"]
  D --> F
  E --> G["throw ConfigError"]
  F -- "issues" --> G
  F -- "valid" --> H{"default org on allowlist?"}
  H -- "no" --> G
  H -- "yes" --> I["cache AppConfig"]
```

## Schema rules

- `EnvSchema` (zod) validates each key. `readEnv` trims every value and **drops empty strings**, so a copied `.env.example` with blank keys means "use the default". Node's `--env-file` sets present-but-empty keys to `""`, which this rule turns into "unset".
- **Base URL.** `ACTION1_BASE_URL` must use `https://`, must not be a known metadata-service host, and trailing slashes are stripped.
- **Flags.** `flagEnv` accepts `true/1/yes` or `false/0/no`, case-insensitively, and empty means off. Any other value is a startup error, so a typo cannot silently disable a safety switch. `parseFlag` reads the validated value as a boolean.
- **Numbers.** Minute settings are validated as digit strings and kept as strings because the payload builders pass them through verbatim. Timeouts are integer milliseconds. `PORT` must be in 1..65535. `ACTION1_LAST_SEEN_STALE_MINUTES` is parsed to a number.
- **Lists.** `ACTION1_ALLOWED_ORG_IDS` must be UUIDs and is lowercased. `ACTION1_TOOLSETS` accepts `all`, `read` and `curated`, combined as an intersection. `MCP_HTTP_ALLOWED_HOSTS` is normalised to bare lowercase hostnames by `normaliseHostname`.
- **Token.** `MCP_HTTP_TOKEN` must be at least 16 characters after trimming. An empty or whitespace-only value counts as unset.
- **Trust proxy.** `TRUST_PROXY` is mapped by `parseTrustProxy` to Express's `trust proxy` setting: `false` (default), `true`, `loopback`, an integer hop count, or a pass-through CIDR or IP list.
- **Log level.** `ACTION1_LOG_LEVEL` is case-folded and must be a syslog level. The logger also reads it directly at import, outside `loadConfig()` (see below).

### Errors and startup

`ConfigError` carries one self-contained issue line per problem, for example `KEY is not set.` or `KEY is invalid: <rule>`. The wording is chosen so the secret redactor leaves it alone. At startup, `src/index.ts` writes each issue to stderr as one line, logs one JSON fatal record, and exits with status 1, without a stack trace. A missing setting is not a crash.

HTTP startup refusals reuse the same error type. `assertHttpStartupConfig` in `src/http.ts` refuses to build the app without `MCP_HTTP_TOKEN`, unless `MCP_HTTP_ALLOW_NO_AUTH` is set on a loopback bind. It also refuses a wildcard bind without `MCP_HTTP_ALLOWED_HOSTS`. Transport behaviour is described in [Runtime and transports](runtime-and-transports.md).

### ENV_VARS documentation table

`ENV_VARS: Record<EnvKey, { group, summary }>` is typed against the schema keys, so a new schema key without documentation does not compile. Each entry is assigned one of four groups: `required`, `recommended`, `optional` or `http`. `--help` renders from this table. The test suite holds `.env.example` and the README configuration table to the same key set (see [Tests](#focused-tests)).

## Setting groups

The table below groups the keys by purpose. The `ENV_VARS` table in `src/config.ts` is authoritative for the exact ranges and wording. Only the stable defaults are listed here.

| Group | Keys | Notes |
|---|---|---|
| Required | `ACTION1_BASE_URL`, `ACTION1_CLIENT_ID`, `ACTION1_CLIENT_SECRET` | Base URL must be `https://` and not a metadata host (169.254.169.254, metadata.google.internal); trailing slashes stripped. |
| Recommended | `ACTION1_ORG_ID`, `ACTION1_ALLOWED_ORG_IDS` | `ACTION1_ORG_ID` must itself be on the allowlist if one is set. |
| Safety switches | `ACTION1_ALLOW_DESTRUCTIVE`, `ACTION1_ALLOW_ACCOUNT_OPS`, `ACTION1_ALLOW_ENTERPRISE_OPS`, `ACTION1_DESTRUCTIVE_AUTO_CONFIRM`, `ACTION1_TOOLSETS`, `ACTION1_REDACT_PII` | Flags default off. Semantics in [Destructive guard](../security/destructive-guard.md) and [Redaction and audit](../security/redaction-and-audit.md). |
| Behaviour | `ACTION1_DEFAULT_TIMEOUT_MINUTES` (10), `ACTION1_DEFAULT_RETRY_MINUTES` (1440), `ACTION1_LAST_SEEN_STALE_MINUTES` (10), `ACTION1_REQUEST_TIMEOUT_MS` (60 000), `ACTION1_TOKEN_TIMEOUT_MS` (15 000), `ACTION1_LOG_LEVEL` (info) | Minutes are kept as digit strings because payload builders pass them verbatim. |
| HTTP only | `PORT` (3000), `HOST` (127.0.0.1), `MCP_HTTP_TOKEN` (>= 16 chars), `MCP_HTTP_ALLOW_NO_AUTH`, `MCP_HTTP_ALLOWED_HOSTS`, `MCP_HTTP_ALLOWED_ORIGINS`, `TRUST_PROXY` (false) | Enforcement in [Runtime and transports](runtime-and-transports.md). |
| Credential source | `ACTION1_KEYCHAIN` | macOS only. Not in `.env.example`. |

`AppConfig` is the typed output of `loadConfig()`. `ACTION1_LOG_LEVEL` is also read directly by `src/utils/logger.ts` at import time, so a value read before `loadConfig()` does not follow later changes.

## Org resolution

`resolveOrgId(override, cfg)` returns the `org_id` argument or `ACTION1_ORG_ID`, and throws when neither is set. It then calls `assertOrgAllowed`, which checks the allowlist case-insensitively and is a no-op when `ACTION1_ALLOWED_ORG_IDS` is empty. On success it records the org on the current request context for audit lines. Tools must go through `resolveOrgId` rather than reading `defaultOrgId`; within `src/`, `defaultOrgId` is only assigned in `loadConfig` and read in `resolveOrgId`. Org ids inside bodies and raw paths are checked separately by `src/tools/orgScope.ts` ([Destructive guard](../security/destructive-guard.md#organization-scope)).

## macOS Keychain source (`src/keychain.ts`)

With `ACTION1_KEYCHAIN=true`, `fillFromKeychain` copies each entry of `KEYCHAIN_KEYS` (`ACTION1_BASE_URL`, `ACTION1_ORG_ID`, `ACTION1_CLIENT_ID`, `ACTION1_CLIENT_SECRET`, `MCP_HTTP_TOKEN`) that the environment leaves unset. It does this by running `/usr/bin/security find-generic-password` with the service set to the env var name, the account set to the login user, `-w` for the password only, and a 10 s timeout. Its properties:

- The environment wins over the Keychain. The secret travels only through the child's stdout pipe. `KeychainError` messages name the service and the exit status, never the child's output.
- Exit status 44 means "not found" and the key is skipped. Any other failure is reported as one config issue, and lookups stop, because a locked Keychain would fail every key the same way.
- On a non-darwin platform the flag yields a config issue instead of silently falling back.
- An invalid flag value is not looked up. The schema reports the flag itself.
- `scripts/keychain-store.sh` stores items with `read -rs` for hidden prompts and hands the values to `security -i` through a pipe, so values never reach argv, files or shell history. It then checks each item with `find-generic-password`. Tests inject `KeychainOptions` (`file`, `account`, `securityPath`, `platform`, `timeoutMs`).

This is the credential route for laptops. Project policy keeps secrets out of `.env` files (`.env` is git-ignored), and servers keep them in a root-owned file outside the checkout instead ([Security](../security/index.md)).

## MCPB credential source (`mcpb/manifest.json`)

The MCPB bundle does not read the Keychain. Claude Desktop shows the install wizard, stores the sensitive fields in its own secure storage and passes the values to the server as environment variables. In the manifest, `server.mcp_config.env` maps each env var to a `user_config` field with the exact form `${user_config.<field>}`:

| Env var | `user_config` field | Notes |
|---|---|---|
| `ACTION1_BASE_URL` | `action1_base_url` | Required; default is the EU API URL. |
| `ACTION1_ORG_ID` | `action1_org_id` | Required in the wizard; not marked sensitive. |
| `ACTION1_CLIENT_ID` | `action1_client_id` | Sensitive. |
| `ACTION1_CLIENT_SECRET` | `action1_client_secret` | Sensitive. |
| `ACTION1_ALLOW_DESTRUCTIVE` | `allow_destructive` | Boolean checkbox, default `false`. |

The manifest deliberately exposes only these five variables. It does not map `ACTION1_KEYCHAIN`, the account and enterprise switches, or the HTTP settings; the manifest description states that account operations stay disabled in this bundle. `mcpb/README.md` names the non-HTTP variables the bundle does not expose. Claude Desktop passes a boolean checkbox as the string `"true"` or `"false"`, which the flag parser accepts.

## Agent setup and repository rules

`CLAUDE.md` is the agent-driven shortcut for installing the Action1 MCP bundle into Claude Desktop. It applies when the checkout owner asks an AI coding agent to set the server up. Development work follows `docs/CONTRIBUTING.md` instead. The agent reads the whole file first, runs the steps in order, and stops to ask the user only at its `ASK USER` points.

**Prerequisites and build.** The agent checks for Node 22.12 or newer, bun 1.3 or newer, git and an installed Claude Desktop. Missing tools are an `ASK USER` stop; the agent does not install Node, bun or Claude Desktop on the user's machine. It then builds from this checkout with `bun install --frozen-lockfile` and `bun run build:mcpb`. The build script (`build:mcpb` in `package.json`) always does a clean build and writes `dist/action1-mcp-<version>.mcpb`. Upstream npm packages and upstream release `.mcpb` files are not to be used, because this fork publishes no release.

**Credentials (never through the chat).** The install wizard collects the credentials itself; the agent never asks for, reads, stores or repeats the API client ID or client secret, even if the user offers them. The wizard asks for five fields: the Action1 API base URL (the region, with the EU URL as default), the organization ID, the API client ID, the API client secret, and the "Allow destructive operations" checkbox. The agent recommends a credential whose Action1 role has only the permissions the user needs; a read-only role is enough for a first test. If a client ID or secret was ever pasted into a chat, the user is told to treat it as exposed, create a new credential and delete the old one. No credential is written to any file in the repository or committed, and no `.env` file is created or modified.

**Install and verify.** The user installs the `.mcpb` by double-clicking it, dragging it onto Claude Desktop, or choosing Settings > Extensions > Install from file. The checkbox stays unchecked (read-only) for the first install. After a restart, the user asks for the Action1 tool list, expecting `action1_`-prefixed tools, and runs the read-only smoke test `action1_list_organizations`. Failure paths: no tools means the extension is not enabled or did not install; a `401` means the client ID or secret is wrong or the base URL is for another region, and the values are re-entered in the extension's Configure dialog; a `403` means the credential's role lacks that permission, see the permissions reference.

**Updating.** For a newer version the user runs `git pull`, `bun install --frozen-lockfile` and `bun run build:mcpb`, then installs the new `.mcpb` through Settings > Extensions. Stored settings carry over, so the wizard does not ask again.

**Prohibited during setup.** The agent does not edit `claude_desktop_config.json` by hand (that is the power-user path in `docs/INSTALLATION.md`), does not tick the destructive checkbox without the user's explicit decision, does not run state-changing tools (run script, deploy, reboot) while verifying, and does not install or run any npm package of this server.

**Other hosts.** For hosts other than Claude Desktop, `CLAUDE.md` points to `docs/INSTALLATION.md` Option C, which runs `node /absolute/path/to/action1-mcp/dist/index.js`. The user stores the credentials with `scripts/keychain-store.sh` in their own terminal, never in the chat, and the host configuration sets `ACTION1_KEYCHAIN=true`. Credentials therefore reach the process through the Keychain or the MCPB wizard, never through repository files.

## Change guidance

- **Add an env setting**: add it to `EnvSchema`, `ENV_VARS`, `AppConfig` and the `loadConfig` mapping. Add it to `.env.example` (unless it is macOS-only, like `ACTION1_KEYCHAIN`). If it should be a wizard field, add a `user_config` entry and an `mcp_config.env` mapping in `mcpb/manifest.json`, and update the README configuration table and `mcpb/README.md`. Add tests in `tests/unit/config.test.ts` and `tests/unit/configEnv.test.ts`.
- **Stale config pitfall**: a value read before `loadConfig()` (like the logger's level) does not follow later changes. Tools must read settings through `loadConfig()`, never `process.env`.
- **Never log or echo the client secret.** Error helpers rely on key-name and pattern redaction ([Redaction and audit](../security/redaction-and-audit.md)).
- Keychain lookups are injected through `KeychainOptions`, so tests can use a fake `securityPath` and need no real Keychain.

## Focused tests

- `tests/unit/configEnv.test.ts` loads the real `.env.example` with only the required keys, checks that empty and whitespace values count as unset, checks numeric and log-level validation, and holds the `.env.example` key set to `ENV_VARS` (minus `ACTION1_KEYCHAIN`).
- `tests/unit/config.test.ts` pins the base-URL rules (https only, metadata hosts rejected, trailing slashes stripped), the `MCP_HTTP_TOKEN` length rules and the request and token timeouts.
- `tests/unit/keychain.test.ts` covers the lookup (not found, byte-exact values, error messages without child output, timeout) and `loadConfig` under `ACTION1_KEYCHAIN` (env wins, one lookup per failed run, non-macOS refusal).
- `tests/unit/keychainStore.test.ts` drives `scripts/keychain-store.sh` on macOS and reads back the stored values.
- `tests/unit/mcpbManifest.test.ts` checks that every `mcp_config.env` key is a known env var, that every required variable is mapped, that each mapping is a `${user_config.<field>}` reference used by a defined field, that flag fields are booleans, and that the README and `mcpb/README.md` match `ENV_VARS`.
