---
type: Delivery Guide
title: Build, MCPB bundle, release rules and CI
description: "How the psd401 fork of action1-mcp is built and delivered: the bun and tsc build, the reproducible MCPB bundle script and manifest, the no-publish rule and inert upstream metadata, and the CI and PSD401 reusable workflows with the checks each one runs."
tags: [ci, build, mcpb, bun, release, supply-chain]
openwiki:
  roles: [delivery, operations]
  change_kinds: [build, packaging, ci, supply-chain]
  source_paths: [package.json, scripts/build-mcpb.sh, scripts/reproducible-zip.mjs, scripts/third-party-notices.mjs, scripts/generated-manifest.mjs, mcpb/manifest.json, mcpb/README.md, glama.json, server.json, CLAUDE.md, .github/workflows/ci.yml, .github/workflows/psd-ci.yml, .github/workflows/security-scan.yml, .github/workflows/claude-review.yml, .github/workflows/dependabot-auto-merge.yml, .github/workflows/spec-drift.yml, .github/workflows/openwiki-update.yml, docs/maintainers/repo-settings.md, vitest.config.ts, vitest.e2e.config.ts]
  test_paths: [tests/unit/releaseChain.test.ts, tests/unit/psdFork.test.ts, tests/unit/mcpbManifest.test.ts, tests/unit/reproducibleZip.test.ts, tests/unit/thirdPartyNotices.test.ts, tests/unit/serverContract.test.ts, tests/e2e/artifacts.test.ts, tests/integration/binSymlink.test.ts]
  invariants: ["bun is the package manager; no npm or npx in package scripts, scripts/ or workflows, and no package-lock.json.", "package.json is private and no workflow publishes a package, a GitHub release or a registry entry; there is no release.yml or mcp-registry.yml.", "Every workflow action is pinned to a full commit SHA and every job with steps has a timeout; jobs that only call a reusable workflow are exempt.", "Two MCPB builds of the same commit are byte-identical because the zip timestamp is SOURCE_DATE_EPOCH, by default the HEAD commit time.", "Every ci.yml job is named as a required check in docs/maintainers/repo-settings.md."]
  validation_commands: ["bunx vitest run tests/unit/releaseChain.test.ts tests/unit/psdFork.test.ts tests/unit/mcpbManifest.test.ts --reporter=dot"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-21T08:06:30.340Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-a2f4abc06f837a45024baadd
    resource: repo://.github/workflows/claude-review.yml
  - id: openwiki-source-0767dcdcf3570ba72e794f9b
    resource: repo://.github/workflows/dependabot-auto-merge.yml
  - id: openwiki-source-6d4b4e707b8d60b6ccfa3425
    resource: repo://.github/workflows/openwiki-update.yml
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-2ec11422580d5c42b11b6396
    resource: repo://.github/workflows/security-scan.yml
  - id: openwiki-source-dab4e0117b5c63e86e697957
    resource: repo://.github/workflows/spec-drift.yml
  - id: openwiki-source-8038dca02791074513aa5725
    resource: repo://BACKLOG.md
  - id: openwiki-source-a2371d6362e5db4bc834ad03
    resource: repo://CLAUDE.md
  - id: openwiki-source-91bae37489ca96f0be706fb8
    resource: repo://docs/maintainers/repo-settings.md
  - id: openwiki-source-82895ec8ce544fa4278f34c6
    resource: repo://glama.json
  - id: openwiki-source-f905f7f25219079618b8b843
    resource: repo://mcpb/manifest.json
  - id: openwiki-source-413a8058db9868d6930032f6
    resource: repo://mcpb/README.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-1546dc8b419dc049a778c681
    resource: repo://scripts/build-mcpb.sh
  - id: openwiki-source-c171fe32fa91630ca72eff78
    resource: repo://scripts/keychain-store.sh
  - id: openwiki-source-1ba0211e8fa113c35adc97a7
    resource: repo://scripts/reproducible-zip.mjs
  - id: openwiki-source-522bff071b99a64737d88397
    resource: repo://scripts/third-party-notices.mjs
  - id: openwiki-source-1dc440f1c32e4b1aa3404861
    resource: repo://server.json
  - id: openwiki-source-a48aa494c09f7146771aa4d3
    resource: repo://src/prompts/index.ts
  - id: openwiki-source-19a209672808dbc8e8fb9bee
    resource: repo://src/resources/index.ts
  - id: openwiki-source-bab14b910effc5d94cd79762
    resource: repo://tests/e2e/artifacts.test.ts
  - id: openwiki-source-1837295cfa40cea75f040e80
    resource: repo://tests/unit/mcpbManifest.test.ts
  - id: openwiki-source-6af8803d1d88d649510f056b
    resource: repo://tests/unit/psdFork.test.ts
  - id: openwiki-source-1cb02b7db632b630b112091d
    resource: repo://tests/unit/releaseChain.test.ts
  - id: openwiki-source-250882d809d4311ca786c79d
    resource: repo://tests/unit/reproducibleZip.test.ts
  - id: openwiki-source-21e0395d38c4276a1d8937c6
    resource: repo://tests/unit/serverContract.test.ts
  - id: openwiki-source-98d5ddb014a0fd4d678f6f2a
    resource: repo://tsconfig.json
  - id: openwiki-source-fbadcd8591b65031efaaedce
    resource: repo://vitest.config.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-21T08:06:30.340Z" }
---

# Build, MCPB bundle, release rules and CI

This repository is the Peninsula School District (PSD401) fork of `mguttmann/action1-mcp`. It is built with bun, runs on Node 22.12 or newer, and **publishes nothing**. The fork's CHANGELOG states this under "Unreleased (psd401 fork)". The only artifacts a user gets are built from a checkout: the compiled `dist/` output and the `.mcpb` bundle that `scripts/build-mcpb.sh` produces.

Some upstream metadata is kept but is inert. `server.json`, `glama.json` and `mcpName` in `package.json` still describe the upstream listing, and no workflow reads them to publish anything.

## Build commands

| Command | Produces | Notes |
|---|---|---|
| `bun run build` | `dist/` via `tsc` | `tsc` compiles `src/` (`rootDir` is `src`, `outDir` is `dist`, tests excluded). `bin` is `dist/index.js`. `files` excludes `dist/codegen`, `dist/**/*.mcpb` and `dist/**/*.cdx.json`. |
| `bun run typecheck` | nothing | `tsc --noEmit`, the source typecheck. |
| `bun run typecheck:tests` | nothing | `tsc -p tsconfig.test.json`, the typecheck of the test tree. |
| `bun run build:mcpb` | `dist/action1-mcp-<version>.mcpb` | Runs `scripts/build-mcpb.sh`. Described below. |
| `bun run check` | nothing | Pre-PR gate: `lint`, `typecheck`, `typecheck:tests`, `format:check`, then `test`. ESLint needs Node 22.13 or newer. |

The `prepack` script runs `clean` and `build`. The package is private, so it is not expected to be packed for publication. `scripts/generated-manifest.mjs` is a parsing helper for the documentation scripts that read the generated tool index as text; it is not part of the build or the bundle.

## The MCPB bundle

`scripts/build-mcpb.sh` is the only supported way to build the bundle. Every run is a clean build. The script resolves `SOURCE_DATE_EPOCH` from the HEAD commit time, and it refuses to run outside a git checkout unless that variable is already set.

```mermaid
flowchart TD
  A["bun run build:mcpb"] --> B["Set SOURCE_DATE_EPOCH from HEAD commit time"]
  B --> C["Wipe dist and build/mcpb, then run tsc"]
  C --> D["Stage manifest, README, LICENSE, NOTICE and compiled JS without codegen"]
  D --> E["Copy package.json without scripts and bun.lock into the stage"]
  E --> F["bun install frozen lockfile, production, ignore-scripts"]
  F --> G["Drop devDependencies from staged package.json and remove bun.lock"]
  G --> H["third-party-notices gate on the license allowlist"]
  H --> I["mcpb validate, then mcpb pack"]
  I --> J["reproducible-zip rewrites the archive"]
  J --> K["dist action1-mcp-version.mcpb with its SHA-256 printed"]
```

Caption: the staged pipeline of `scripts/build-mcpb.sh`; each step fails the build on error (`set -euo pipefail`).

What the bundle contains and why:

- **Clean compile.** `dist/` and `build/mcpb` are deleted first, so no file from an earlier build can reach the bundle. The e2e suite builds over a deliberately stale `dist/` to check this.
- **Compiled runtime only.** Only `*.js` files are copied from `dist/`, excluding `codegen/`. There are no declarations and no source maps.
- **Runtime dependencies as locked.** The staged `package.json` keeps `dependencies` and loses `scripts`. `bun install --frozen-lockfile --production --ignore-scripts --no-save` installs the tree from `bun.lock`. The `devDependencies` key is then removed from the staged manifest and `bun.lock` is deleted.
- **Legal files.** `LICENSE`, `NOTICE` when the repository has one, and a generated `THIRD_PARTY_NOTICES.md`. `scripts/third-party-notices.mjs` lists every installed package with its license text and exits non-zero on a license outside its allowlist (MIT, ISC, BSD-2-Clause, BSD-3-Clause, Apache-2.0, 0BSD, BlueOak-1.0.0, CC0-1.0, Unlicense). The allowlist is extended only after a license review.
- **Pinned packer.** `@anthropic-ai/mcpb` 2.1.2 is a devDependency. `mcpb validate` checks the staged `manifest.json`, then `mcpb pack` writes the archive.

### Reproducible archive

`mcpb pack` stamps the current time on every entry and keeps the build machine's file order and modes. `scripts/reproducible-zip.mjs` therefore rewrites the archive in place:

- entries are sorted by name;
- every entry gets one timestamp, `SOURCE_DATE_EPOCH`, encoded in UTC (the script sets `TZ=UTC` itself);
- the mode is 0755 for files with any execute bit and 0644 otherwise, read from the staged source directory;
- the archive is re-zipped with fflate at deflate level 9, the same library and level `mcpb pack` uses.

It rejects an integer-like entry name, which JavaScript object keys would reorder, and it refuses a `SOURCE_DATE_EPOCH` before 1980, the start of the zip DOS date range.

`tests/unit/reproducibleZip.test.ts` stages the same files in two orders with different modes, mtimes and time zones, and requires identical bytes. The CI job `mcpb-reproducible` checks the same property across two checkouts.

### The manifest contract

`mcpb/manifest.json` is the Claude Desktop contract. Its `user_config` has five fields: the Action1 API base URL (with a European default), the default organization ID, the API client ID and secret (both marked `sensitive`), and `allow_destructive`, a boolean that defaults to `false`. `server.mcp_config.env` maps those fields to `ACTION1_BASE_URL`, `ACTION1_ORG_ID`, `ACTION1_CLIENT_ID`, `ACTION1_CLIENT_SECRET` and `ACTION1_ALLOW_DESTRUCTIVE`. The server starts as `node ${__dirname}/server/index.js`.

`tests/unit/mcpbManifest.test.ts` checks this mapping against `ENV_VARS` in `src/config.ts`. Every mapped key must be an env var the server reads, every required env var must be mapped, each value must be exactly one `${user_config.<field>}` reference, and every user_config field must be used. Switches named `ACTION1_ALLOW_*` or `ACTION1_REDACT_*` must be booleans with a boolean default. The Node range in `compatibility` must equal `engines` in `package.json`. The test also requires that the README configuration table lists exactly the env vars of `ENV_VARS`, and that `mcpb/README.md` names every non-HTTP setting the bundle does not expose. Those settings keep their defaults inside the bundle, so account and enterprise operations stay refused. For the full configuration model, see [Configuration](../architecture/configuration.md).

## No-publish rule and inert metadata

`tests/unit/releaseChain.test.ts` holds the no-publish rule in place:

- no workflow file named `release.yml` or `mcp-registry.yml` exists;
- no workflow text contains `npm publish`, `bun publish`, `mcp-publisher`, `softprops/action-gh-release` or `gh release`;
- `package.json` has `"private": true`, so npm and bun refuse to publish it.

`server.json` is the MCP Registry identity document, kept with the fork's name `io.github.psd401/action1-mcp`, the fork repository URL and the `package.json` version. The test requires that `server.json` has no `packages` entry, so it names no installable package. `package.json` `mcpName` must equal the same name. `glama.json` still lists the upstream maintainer under the Glama server schema.

The documentation follows the same rule. `docs/maintainers/repo-settings.md` says the fork has no release workflow, no npm trusted publishing and no registry entry, and it explains that `glama.json` stays for upstream's listing. `mcpb/README.md` says the fork publishes no bundle, with no GitHub release and no `SHA256SUMS` file. The `npm distribution in the docs` test fails if any Markdown file outside `CHANGELOG.md` and `docs/adr/` tells the reader to run or install this package with `npx`, `bunx`, `npm install` or `bun add`. The fork is installed from its own checkout instead.

## CI workflow (`.github/workflows/ci.yml`)

`ci.yml` runs on every pull request, on a weekly schedule (Monday 05:23 UTC) and on manual dispatch. It has no push trigger for `main`: its header comment says a check does not re-run after the merge, so the checks gate pull requests. Its permissions are `contents: read`, and a concurrency group cancels superseded runs of the same ref. Every job that runs bun uses `oven-sh/setup-bun` pinned to bun 1.3.9 and runs `bun install --frozen-lockfile`. The `changes` and `gitleaks` jobs do not install bun.

| Job | What it runs | Run locally when |
|---|---|---|
| `test (22)`, `test (24)`, `test (26)` | `bun run lint`, `typecheck`, `typecheck:tests`, `test`, `build` on three Node lines. Node 22 is the oldest supported line. | Any source change: `bun run check` |
| `node-floor` | On exactly Node 22.12.x, `bun run build` and `bun run test`, then `scripts/tools-list-snapshot.mjs` and `scripts/assert-baseline-tools.mjs` check the built server's tool list. Lint is not run here because ESLint 10 needs Node 22.13. | Code that uses newer Node or stdlib APIs |
| `format` | `bun run format:check` on Node 24 | `bun run format` |
| `coverage` | `bun run test:coverage`, which fails below the global thresholds and the per-file floors in `vitest.config.ts`. The per-file floors cover the destructive guard, org scope, raw, http, pii and retry modules. | Touching those modules: `bun run test:coverage` |
| `audit` | `bun audit --audit-level=high` over `bun.lock`, dev dependencies included | Changing dependencies or overrides |
| `deploy-path` | Builds, deletes `node_modules`, reinstalls with `--production --ignore-scripts`, fails if any devDependency is still present, then starts the server and checks the baseline tools. Mirrors the production install in `docs/DEPLOYMENT.md`. | Changing dependencies or runtime files |
| `mcpb-reproducible` | Builds the bundle in two checkouts (`first` and `second`, with different umasks) and compares SHA-256. On a mismatch it prints a zip listing diff. | Changing the build script or manifest |
| `codegen-roundtrip` | `bun run codegen`, then fails if `git status --porcelain` reports anything under `src/tools/generated/`, `src/codegen/spec/` or `src/spec/`, including untracked files | Any generator or spec change; see [Codegen and spec](../workflows/codegen-and-spec.md) |
| `e2e (22)`, `e2e (24)` | `bun run test:e2e` (see below) | Packaging or entry-point changes; needs registry access |
| `changes` | On a pull request, lists the changed files and sets `docs_only` to true only when every file ends in `.md` or is `openwiki/.last-update.json`. Other events never set it. | Changing the docs-only rule |
| `cross-os (windows-latest)`, `cross-os (macos-latest)` | `bun run build:mcpb` in bash, then the compiled server and the unpacked bundle both list the baseline tools. Skipped on a docs-only pull request, which counts as passing in the ruleset; runs on every other event. | Shell script changes; `*.sh` files stay LF per `.gitattributes` |
| `gitleaks` | Downloads gitleaks 8.30.1, verifies its SHA-256, and scans the full git history with the repository's `.gitleaks.toml` | Never put real secrets in docs or tests; use placeholders |

The `e2e` job is the slowest check. `tests/e2e/artifacts.test.ts`, run by `vitest.e2e.config.ts`, first plants a stale `dist/` with an old entry point, a stale module and an old bundle, then runs the real `scripts/build-mcpb.sh`. It checks that:

- the stale files are gone and the bundle has no codegen, nested bundle or stale module;
- the installed runtime tree matches `bun.lock`, with every required package present and no unexpected package;
- `THIRD_PARTY_NOTICES.md` lists every installed package and version;
- `dist/index.js` and the unpacked bundle both answer `tools/list` over stdio;
- the bundle starts from its resolved `mcp_config` with dummy wizard answers, and reports the destructive switch in its instructions;
- `action1_list_organizations` succeeds against a local HTTPS stub, with one token request and a bearer header;
- `dist/index.js --http` refuses to start without `MCP_HTTP_TOKEN`, and answers `401` without a valid bearer token and `200` with one;
- a second clean build gives the same SHA-256.

No Action1 API is reached in any of these checks.

## Other workflows

| Workflow | Trigger | What it runs |
|---|---|---|
| `psd-ci.yml` (PSD CI) | Pull requests only | Calls `PSD401/.github` reusable `reusable-psd-ci.yml`, which installs with bun, runs the repository's own `package.json` scripts and a gitleaks scan. Token is `contents: read`. |
| `security-scan.yml` (Security Scan) | Pull requests, pushes to `main`, weekly on Monday 09:00 UTC, manual | Calls `reusable-security-scan.yml`, with `contents: read` only. |
| `claude-review.yml` (Claude Review) | Pull request opened, synchronized, reopened or marked ready | Calls `reusable-claude-review.yml`. The job grants `id-token: write` for the reusable's OIDC exchange, and it is skipped for `dependabot[bot]` actors. |
| `dependabot-auto-merge.yml` | Pull requests from Dependabot | Calls `reusable-dependabot-auto-merge.yml` pinned to PSD401 v1.23.0, with squash merge. The reusable enables auto-merge only for patch updates of development dependencies and for patch or minor bumps of the shared PSD401 workflows. Every other Dependabot PR waits for a person. |
| `spec-drift.yml` (Spec drift) | Weekly on Monday 06:17 UTC, manual | `node scripts/fetch-spec.mjs --check` on Node 24, with no package install. A red run means Action1's live Swagger UI no longer ships the pinned spec in `src/codegen/spec/openapi.sha256`. Refresh it as `src/codegen/spec/SOURCE.md` describes. |
| `openwiki-update.yml` (OpenWiki Update) | Manual dispatch, pushes to `main` that do not touch only `openwiki/**`, weekly on Monday 08:00 UTC | Calls `PSD401/.github` `reusable-openwiki.yml`, pinned to tag v1.24.8, with `base_branch: main` and the `BEDROCK_API_KEY` and `PSD_AUTOMATION_APP_PRIVATE_KEY` secrets. The caller token only reads (`contents` and `pull-requests`). Writes go through the psd-automation GitHub App. The workflow regenerates this wiki. |

Three PSD401 callers (`psd-ci`, `security-scan` and `claude-review`) pin `PSD401/.github` to the same commit, `406c3d2a`, which is tag v1.21.0. `openwiki-update` pins commit `b4d1e73d` (tag v1.24.8), and the Dependabot auto-merge caller pins commit `fee7c33b` (tag v1.23.0). Because these callers reuse the organisation's workflows, their behaviour is not fully visible in this repository; this page describes only what the caller files pass in.

There is no `license-check.yml` in this repository. `docs/maintainers/repo-settings.md` says the license check runs inside `security-scan`.

The `main` ruleset requires the check names of every `ci.yml` job, plus the three PSD checks (`psd-ci / psd-ci`, `security-scan / security-scan`, `claude-review / claude-review`). `docs/maintainers/repo-settings.md` lists them, and `tests/unit/releaseChain.test.ts` fails if a `ci.yml` job is missing from that list. Adding a job therefore requires updating the settings document in the same change.

## Rules enforced by tests

`tests/unit/psdFork.test.ts` and `tests/unit/releaseChain.test.ts` read the workflow files and `package.json` as text. They enforce:

- **bun only.** No `npm` or `npx` appears in a `package.json` script, in a workflow line that is not a comment, or in any `scripts/` file outside comments. Every `bun install` in a workflow uses `--frozen-lockfile`, and `bun.lock` is tracked while `package-lock.json` is not.
- **Pinned actions.** Every `uses:` outside `./` local references ends in a 40-character commit SHA.
- **Timeouts.** Every job that runs steps sets `timeout-minutes`. A job that only calls a reusable workflow cannot set one, so it is exempt.
- **OIDC scope.** `id-token: write` appears only in a job that calls a `PSD401/.github` `reusable-*.yml`, and no workflow sets it at the workflow level.
- **No blanket secrets.** No workflow passes `secrets: inherit`.
- **Read-only PSD callers.** `psd-ci.yml` and `security-scan.yml` set `permissions: contents: read` at the top.
- **Audit gate.** The `audit` job runs `bun audit --audit-level=high`.
- **Inspector pin.** Any `bunx` or `npx` call of `@modelcontextprotocol/inspector` must name a version. The `inspector` script in `package.json` runs `@modelcontextprotocol/inspector@2.12.0` with `-e ACTION1_KEYCHAIN=true`, and it must end with the same `ACTION1_KEYCHAIN=true node dist/index.js` invocation that `docs/INSTALLATION.md` shows for `--help`.
- **Workflow inventory.** The test requires the files in `.github/workflows/` to match a fixed list of seven names (`ci.yml`, `claude-review.yml`, `dependabot-auto-merge.yml`, `openwiki-update.yml`, `psd-ci.yml`, `security-scan.yml` and `spec-drift.yml`), so a new workflow has to be added to that list on purpose.

`package.json` also carries dependency `overrides` for `cross-spawn`, `tmp`, `node-forge` and `zod`. `BACKLOG.md` records the `tmp`, `node-forge` and `zod` overrides as patches for high advisories in the MCPB CLI's dependency tree, to be dropped once the CLI ships fixed versions. They are not a runtime dependency change: the production install drops `node_modules` before it reinstalls, so the CLI does not ship.

## Version bumps

The version appears in three files: `package.json`, `mcpb/manifest.json` and `server.json`. Keep them in step.

- `tests/unit/releaseChain.test.ts` requires `server.json` to name the `package.json` version.
- `tests/unit/serverContract.test.ts` requires the MCPB manifest to carry the `package.json` version, and `SERVER_VERSION`, `--help` and `/healthz` report the same value. `src/version.ts` reads the version from `package.json`.
- `tests/e2e/artifacts.test.ts` requires the bundle's `manifest.json` and `server/package.json` to carry it.

## Agent install flow (CLAUDE.md)

[`CLAUDE.md`](../../CLAUDE.md) is the agent-facing setup script for a user who asks an AI coding agent to set this server up in Claude Desktop. It is a build-and-verify flow, not a development guide; development work follows [`docs/CONTRIBUTING.md`](../../docs/CONTRIBUTING.md). The agent reads the whole file first, executes the steps in order, and stops to ask the user only at the points marked **`ASK USER`**. Its steps are:

1. **Prerequisites.** Check `node -v` (22.12 or newer), `bun --version` (1.3 or newer) and `git`, and confirm Claude Desktop is installed. A Node or bun version below the minimum, or a missing bun, stops the flow. The agent asks the user to install anything missing and does not install Node, bun or Claude Desktop itself. Upstream's GitHub Releases downloads and the upstream npm package are not offered, because the fork publishes no release.
2. **Build.** In the repository root, run `bun install --frozen-lockfile` and then `bun run build:mcpb`. The expected output is `dist/action1-mcp-<version>.mcpb`, and the script prints its path on its last lines for the install step. `build:mcpb` always does a clean build and needs registry access. If the install fails (offline, behind a proxy or missing build tools), the agent asks the user to diagnose it rather than retrying.
3. **Credentials.** The agent never asks for, reads, stores or repeats the API client ID or secret, and does not accept them if the user offers them. The user enters five wizard fields directly into the Claude Desktop install dialog: the Action1 API base URL for their region (Europe `https://app.eu.action1.com/api/3.0` is the default; North America, North America 2, United Kingdom and Australia have their own hosts), the organization ID, the API client ID, the API client secret, and the "Allow destructive operations" checkbox. The checkbox stays unchecked for the first install; even when checked, a state-changing call still needs per-call `confirm: "YES"` and `dry_run: false`. Recommend a credential whose Action1 role has only the permissions the user needs; a read-only role is enough for a first test ([`docs/permissions.md`](../../docs/permissions.md) lists them per tool). If a client ID or secret was ever pasted into a chat, the user treats it as exposed: create a new API credential, use it in the wizard and delete the old one.
4. **Install.** The user opens the `.mcpb` file by double-clicking it, dragging it onto the Claude Desktop window, or choosing Settings > Extensions > Install from file. If Claude Desktop does not recognise `.mcpb` files, the user must update Claude Desktop first.
5. **Verify.** The user restarts Claude Desktop, asks for the Action1 tools (all prefixed `action1_`) and runs the read-only `action1_list_organizations`. The failure branches are:
   - no tools listed: the bundle did not install, so the user checks that the Action1 extension is enabled in Settings > Extensions;
   - `401` or an auth error: the client ID or secret is wrong, or the base URL belongs to another region; the user re-enters the values in Settings > Extensions > the Action1 extension > Configure, in the dialog and not in the chat;
   - `403`: the credential's role lacks a permission for that call; the user checks [`docs/permissions.md`](../../docs/permissions.md) and the role in the Action1 console, and can read the `action1://me` resource or run the `check-my-permissions` prompt to see the role's permissions.

Beyond the steps, CLAUDE.md sets these rules for the agent:

- It does not create or modify any `.env` file, and it does not edit `claude_desktop_config.json` by hand; the MCPB path uses Claude Desktop's own storage.
- It does not install or run any npm package of this server, including the upstream package, and does not download upstream's release `.mcpb` files. For hosts other than Claude Desktop, [`docs/INSTALLATION.md`](../../docs/INSTALLATION.md) Option C runs `node /absolute/path/to/action1-mcp/dist/index.js`; the user stores credentials with `scripts/keychain-store.sh` in their own terminal and sets `ACTION1_KEYCHAIN=true` in the host config.
- It does not check "Allow destructive operations" without the user's explicit decision, and it does not test state-changing tools (run script, deploy, reboot) during verification.

To update, the agent runs `git pull`, `bun install --frozen-lockfile` and `bun run build:mcpb`; the user then re-installs the new `.mcpb` through Settings > Extensions, and the stored settings carry over without the wizard asking again.

If something goes wrong, the agent captures the exact error with credentials and customer data removed, checks [`docs/TROUBLESHOOTING.md`](../../docs/TROUBLESHOOTING.md), and if still stuck shares the redacted error and asks the user whether to open an issue at the fork's GitHub issues page.

## Change guidance

- **Editing a workflow.** Keep every action SHA-pinned, add `timeout-minutes` to new jobs, run `tests/unit/psdFork.test.ts` and `tests/unit/releaseChain.test.ts`, and list every new `ci.yml` job in `docs/maintainers/repo-settings.md`.
- **Editing `build-mcpb.sh`, `reproducible-zip.mjs` or `third-party-notices.mjs`.** `tests/unit/reproducibleZip.test.ts` and `tests/unit/thirdPartyNotices.test.ts` are the cheap checks. The expensive check is `bun run test:e2e`, which builds twice and needs registry access.
- **Editing `mcpb/manifest.json`.** Run `tests/unit/mcpbManifest.test.ts` and keep `mcpb/README.md` in step. Env names must come from `ENV_VARS` in [Configuration](../architecture/configuration.md).
- **Version bump.** Update the three version fields listed above; the release-chain, server-contract and e2e tests check them.
- **Runtime behaviour** of the built artifact is described in [Runtime and transports](../architecture/runtime-and-transports.md). Live-tenant smoke checks are in [Test strategy](../testing/test-strategy.md). The first-run path is in the [Quickstart](../quickstart.md).

The ruleset and repository settings that gate these workflows are maintained in [`docs/maintainers/repo-settings.md`](../../docs/maintainers/repo-settings.md).
