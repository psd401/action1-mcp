---
type: Testing Guide
title: Test strategy, harnesses and behavior-to-test map
description: "How the Vitest suites are layered (unit, integration over the MCP SDK, security, performance, artifact e2e, live smoke), which config runs what, the coverage ratchet and per-file floors, the shared harnesses and spec-backed fake API, which test locks which invariant, and the focused-test workflow."
tags: [testing, vitest, harness, coverage, security-tests]
openwiki:
  roles: [testing]
  change_kinds: [tests, validation]
  source_paths: [TESTING.md, vitest.config.ts, vitest.e2e.config.ts, tests/helpers/mcpHarness.ts, tests/helpers/specStub.ts, tests/helpers/specFixtures.ts, tests/helpers/toolArgs.ts, tests/fixtures/tools-list.baseline.json, scripts/tools-list-snapshot.mjs, scripts/inspector-smoke.sh, scripts/live-shape-check.mjs]
  symbols: [connectHarness, setSweepEnv, stubSpecApi, specExample, sweepToolArgs]
  test_paths: [tests/unit, tests/integration, tests/security, tests/performance, tests/e2e]
  invariants: ["Default bun run test excludes tests/e2e and never reaches a real Action1 tenant.", "Sweep tests derive arguments and responses from tools/list and the vendored spec, so new tools and spec operations are covered without fixtures."]
  validation_commands: ["bunx vitest run <file> --reporter=dot", "bun run test:unit", "bun run test:security"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-15T00:25:14.572Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-000a7add03cfbd0ac1794f3a
    resource: repo://docs/CONTRIBUTING.md
  - id: openwiki-source-09e4fd34eaf58fd8da3d4f9c
    resource: repo://evals/README.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-cbd647eee54921144f512eef
    resource: repo://TESTING.md
  - id: openwiki-source-09d0a761149bbb78d46e800f
    resource: repo://tests/fixtures/tools-list.baseline.json
  - id: openwiki-source-11827d4a1cc8678517f81dd7
    resource: repo://tests/helpers/mcpHarness.ts
  - id: openwiki-source-5b4da4e37c26b1c8dd3916ba
    resource: repo://tests/helpers/specFixtures.ts
  - id: openwiki-source-e2e43dd5b547c7bafa188dcf
    resource: repo://tests/helpers/specStub.ts
  - id: openwiki-source-098dcbcb0795b1293565bf0a
    resource: repo://tests/helpers/toolArgs.ts
  - id: openwiki-source-7fd20684a57f694e5c920014
    resource: repo://tests/integration/evals.test.ts
  - id: openwiki-source-9bffbb45fdd42ee59f1d17fa
    resource: repo://tests/integration/toolsListBaseline.test.ts
  - id: openwiki-source-1a5ebe2419179f603ae085b3
    resource: repo://tests/security/destructiveGuard.matrix.test.ts
  - id: openwiki-source-7143d2392591e9021e32e61b
    resource: repo://tests/security/mutationSweep.test.ts
  - id: openwiki-source-5faa4bd061a361d1a0665b72
    resource: repo://tests/security/orgAllowlist.test.ts
  - id: openwiki-source-5830f3604ed0232f1d8757ca
    resource: repo://tests/security/redirect.test.ts
  - id: openwiki-source-587322630ca0c7d4ca4c25b5
    resource: repo://tests/unit/docsConsistency.test.ts
  - id: openwiki-source-eee72bd60eb53aaf426caffa
    resource: repo://tests/unit/noReviewReferences.test.ts
  - id: openwiki-source-fbadcd8591b65031efaaedce
    resource: repo://vitest.config.ts
  - id: openwiki-source-65d90e39f353cc0869836ae7
    resource: repo://vitest.e2e.config.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-15T00:25:14.572Z" }
---

# Test strategy, harnesses and behavior-to-test map

`TESTING.md` is the authoritative human description (six layers, CI mapping, live shape check); this page is the navigation layer. It reflects `vitest.config.ts`, `vitest.e2e.config.ts`, the `package.json` scripts and the CI workflow as they are today.

## Runner and configuration

- Test runner: Vitest 5 (`vitest` in `devDependencies`), Node environment, `globals: false`, so every test imports its Vitest functions explicitly.
- The default config (`vitest.config.ts`) includes `tests/**/*.test.ts` and excludes `tests/e2e/**`. `bun run test` (`vitest run`) therefore covers unit, integration, security and performance only.
- Timeouts: `testTimeout` and `hookTimeout` are 30 s in the default config, because many tests build the full server or drive a real HTTP app and the 5 s Vitest default was flaky under parallel load. A test that needs longer sets its own timeout.
- The e2e config (`vitest.e2e.config.ts`) includes only `tests/e2e/**/*.test.ts`, with a 60 s test timeout and a 600 s hook timeout, because its `beforeAll` runs the real `scripts/build-mcpb.sh`.
- Coverage is off in the default run. `bun run test:coverage` switches it on with the v8 provider and counts every file under `src/**/*.ts`. It excludes `src/codegen/spec/**` (the vendored OpenAPI snapshot, treated as data) and `src/tools/generated/index.ts` (generator output, which `tests/integration/generatedTools.test.ts` exercises through MCP instead).

## Commands

| Command | What runs | Where it runs |
|---|---|---|
| `bun run test` | all automated categories (unit, integration, security, performance) | CI `test` job on Node 22, 24 and 26; `node-floor` job on Node 22.12.x |
| `bun run test:unit` / `test:integration` / `test:security` / `test:performance` | one directory each | local, focused runs |
| `bun run test:coverage` | the default suite with v8 coverage and the thresholds below | CI `coverage` job |
| `bun run test:e2e` | `tests/e2e` through `vitest.e2e.config.ts` | CI `e2e` job on Node 22 and 24; needs npm registry access |
| `bun run check` | lint (0 warnings), typecheck of source and tests, format check, then `bun run test` | local gate before a pull request (see [Contributing](../../docs/CONTRIBUTING.md)) |
| `bunx vitest run <file> --reporter=dot` | one file, quiet on success and full diagnostics on failure | focused work |

`bun run test:watch` runs Vitest in watch mode. The Node version constraints and the rest of the CI job list are in [Build, release and CI](../delivery/build-release-and-ci.md).

## Layers and harnesses

| Layer | Drives | Key helpers |
|---|---|---|
| `tests/unit` | pure logic, client, config, codegen, payloads, docs consistency | stubbed `fetch`; `tests/helpers/specFixtures.ts` (`specExample` builds records from spec schemas) |
| `tests/integration` | real `buildServer()` through an in-memory MCP client/server pair, the stdio entry, and the real HTTP app on an ephemeral port | `connectHarness` + `setSweepEnv` (`tests/helpers/mcpHarness.ts`; test org constants `TEST_ORG`, `FOREIGN_ORG`), `stubSpecApi` (`specStub.ts`), `sweepToolArgs` (`toolArgs.ts`: minimal valid arguments from the advertised input schema) |
| `tests/security` | guard truth table, org allowlist, redaction, PII, CSV injection, redirect refusal, mutation/raw-request sweeps | same harness; sweeps iterate over `tools/list` |
| `tests/performance` | work counted (serialised chars, cell reads), not wall-clock | `cap.test.ts`, `boundedState.test.ts` |
| `tests/e2e` | built `dist/` and the unpacked MCPB bundle | `vitest.e2e.config.ts`; run only through `test:e2e`, so it is conditional on packaging and entry-point changes |
| Manual | `scripts/inspector-smoke.sh` (output-schema errors only appear at runtime; run before merging tool-schema changes), `scripts/live-shape-check.mjs` (GET-only, value-free report; owner only), live smoke via Keychain credentials | not in CI |

### Harness behaviour

- `connectHarness(name)` builds the real server with `buildServer()`, links a client and server with `InMemoryTransport`, and calls `tools/list` once. The client compiles its output-schema validators from that response, so every later `callTool` result is checked against the advertised output schema.
- `setSweepEnv(switches)` sets the base Action1 credentials and the test org, clears every sweep switch (destructive, account, enterprise, auto-confirm, org allowlist, PII, toolsets) and then applies the given ones. It calls `resetConfigCache()`. Any test that needs config must go through it or call `resetConfigCache()` itself, or the cached config from an earlier test leaks in.
- `stubSpecApi(opts)` replaces the global `fetch`. It answers each request from the vendored OpenAPI spec: the path template matched (literal segments preferred), a minimal record of the documented 200 schema, and list envelopes closed (`next_page: ""`) so a walker stops after one page. A request to a path the spec does not document gets a 404 and is logged with `template: undefined`, so a test can assert that tools call only documented operations. Known undocumented endpoints that curated tools call are answered like their documented equivalent. Options can force an error status or rewrite the body.
- `sweepToolArgs(tool)` builds the minimal valid arguments for a tool from its advertised input schema. Because the sweeps derive both arguments and responses from `tools/list` and the spec, a new tool or spec operation is covered without a fixture.

## Which test locks what

| Invariant (area) | Test |
|---|---|
| Public surface never loses a v0.5.0 tool/input/resource/prompt arg; no new required input; annotations and output schemas stay | `tests/integration/toolsListBaseline.test.ts` (fixture `tests/fixtures/tools-list.baseline.json`; types and enum values are NOT compared) |
| Every registered tool, resource and prompt, annotations, output-schema validity | `tests/integration/server.test.ts`, `toolsListSchemas.test.ts`, `toolSmoke.test.ts` |
| USAGE docs name every curated tool and parameter | `tests/integration/usageDocs.test.ts`, `tests/unit/docsConsistency.test.ts` |
| Server answers to the evaluation questions in `evals/action1-eval.xml` | `tests/integration/evals.test.ts` (checks each answer against the running server; the LLM-driven harness itself is not run here) |
| Guard decisions and texts per env combination | `tests/unit/destructiveGuard.test.ts`, `tests/security/destructiveGuard.matrix.test.ts` |
| Every mutating tool sends exactly once, even on 502 | `tests/security/mutationSweep.test.ts` |
| Raw request over every method/spec path; org paths | `tests/security/rawRequestSweep.test.ts`, `tests/integration/rawRequest.test.ts` |
| Org allowlist in bodies at any depth; fail closed enterprise | `tests/security/orgAllowlist.test.ts` |
| Log/error/success/dry-run redaction; PII keys derived from spec | `tests/security/redaction.test.ts`, `errorRedaction`, `successRedaction`, `dryRunRedaction`, `pii.test.ts`, `piiSweep.test.ts` |
| CSV formula injection | `tests/security/csvSanitize*.test.ts` |
| Audit events and HTTP rejection logging (token never logged) | `tests/integration/auditTrail.test.ts` |
| Cancellation reaches upstream calls | `tests/integration/cancellation.test.ts` |
| HTTP pipeline, startup refusal, readiness, modern protocol | `httpTransport`, `httpEntry`, `httpModernProtocol`, `readiness`, `protocolVersions`, `toolInputLimit` integration tests |
| Retry policy per method, timeouts, path safety, 401 single retry | `tests/unit/clientReliability.test.ts`, `retry.test.ts`, `action1Client*.test.ts` |
| Spec/generated consistency | [Codegen and spec](../workflows/codegen-and-spec.md) tests |
| Fork and release policy | `tests/unit/psdFork.test.ts`, `releaseChain.test.ts` |
| No review finding ids or pass labels in code, tests or docs (BACKLOG.md excepted) | `tests/unit/noReviewReferences.test.ts` |

## Stateful behavior matrix (where to look)

| Behavior | Existing test location |
|---|---|
| Token cache: reuse within lead window; refresh 5 min before expiry; concurrent callers share one request; `invalidate()` refetches; refresh-token path and client-credentials fallback; `expires_in` clamp (60 s..24 h); transient token failures retried, 400 not; hang bounded by `ACTION1_TOKEN_TIMEOUT_MS` | `tests/unit/auth.test.ts` (describe "TokenProvider", "TokenProvider wire format and failure paths"); 401 single re-issue: `action1Client401Retry.test.ts` |
| Readiness token state (`cached`/`failing`/`not_acquired`) | `tests/integration/readiness.test.ts` |
| Cursor walks: fingerprint mismatch rejected, never restarts at 0; filtered walks keep upstream position; `total` only on the final page; oversize placeholder; page cap | `tests/unit/cursor.test.ts`, `pagedListResult.test.ts`, `pagination.test.ts`, `tests/integration/listCorrectness.test.ts` |
| HTTP per-peer state bounded (rate-limit map, rejection-log throttle) and one OAuth token shared across requests | `tests/performance/boundedState.test.ts` |
| Logger throttle (sampling above 1000/min; audit never throttled) | `tests/unit/loggerThrottle.test.ts`, `logger.test.ts`, `loggerFatal.test.ts` |
| Polling: terminal statuses only, progress notifications, start errors | `tests/integration/workflows.test.ts`, `tests/unit/execution.test.ts` |
| Config reuse/reset between tests | `resetConfigCache()` / `setSweepEnv` - isolation between tests depends on calling them |

## Coverage ratchet

`bun run test:coverage` fails (CI `coverage` job) when line, statement, function or branch coverage drops below the global thresholds in `vitest.config.ts`. These thresholds sit a small margin below what the suite reaches and may only go up. The config also sets per-file floors for the security-relevant modules, so a drop in one of them cannot hide behind the global average:

- `src/tools/destructiveGuard.ts`
- `src/tools/orgScope.ts`
- `src/tools/raw.ts`
- `src/http.ts`
- `src/utils/pii.ts`
- `src/client/retry.ts`

When you change one of these files, run `bun run test:coverage` rather than only the focused file: the per-file floors are the first thing to break.

## Change guidance

- Focused loop: run the one file you changed with `bunx vitest run tests/<layer>/<file>.test.ts --reporter=dot`, then the layer (`bun run test:unit` or the matching script), then `bun run check` before a pull request.
- New tool: sweep tests pick it up automatically; add focused unit tests and update `docs/USAGE.md` ([Change recipes](../workflows/change-recipes.md)).
- Tests that need config must set env and call `resetConfigCache()` (or use `setSweepEnv`).
- Tests must not rely on wall-clock time for size or scale properties; count work instead, as `tests/performance` does.
- Do not reference review finding ids in tests or docs (`noReviewReferences.test.ts`).
- Run `bun run test:e2e` when a change touches packaging, the bundle manifest or the entry points; it is not part of `bun run test` and needs registry access.
- Run `scripts/inspector-smoke.sh` (needs a tenant) before merging a change to tool schemas, and run the live checks when a payload or output shape changes. Neither runs in CI.
- Known test gap (tracked in the [Backlog](../quickstart.md#backlog)): the baseline test ignores input types and enum values.
