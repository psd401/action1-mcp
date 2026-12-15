---
type: Playbook
title: Change recipes for recurring extension seams
description: "Evidence-backed recipes for adding or changing a curated tool, wrapper, resource, prompt, generated-tool override, environment variable, guard policy, payload builder or HTTP check, with the full change surface, focused tests and escalation conditions."
tags: [recipes, contributing, extension-points, checklist]
openwiki:
  roles: [workflow, testing]
  change_kinds: [public-api, registration, config, codegen]
  source_paths: [docs/CONTRIBUTING.md, src/server.ts, src/tools/registry.ts, src/config.ts, src/codegen/curated-overrides.ts, src/resources/index.ts, src/prompts/index.ts, src/tools/wrappers/index.ts]
  test_paths: [tests/integration/server.test.ts, tests/integration/toolsListBaseline.test.ts, tests/integration/generatedTools.test.ts, tests/integration/usageDocs.test.ts, tests/unit/naming.test.ts, tests/unit/curatedPaths.test.ts, tests/unit/configEnv.test.ts, tests/unit/mcpbManifest.test.ts, tests/unit/docsConsistency.test.ts]
  invariants: ["A new tool is complete only when it is registered in buildServer (or a register* aggregator), visible in tools/list through the MCP harness, documented in docs/USAGE.md and does not break the v0.5.0 baseline."]
  validation_commands: ["bunx vitest run tests/integration/server.test.ts tests/integration/toolsListBaseline.test.ts tests/integration/usageDocs.test.ts --reporter=dot"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-15T00:25:14.572Z
sources:
  - id: openwiki-source-000a7add03cfbd0ac1794f3a
    resource: repo://docs/CONTRIBUTING.md
  - id: openwiki-source-7a5320cbbc99bb0ef863d671
    resource: repo://docs/USAGE.md
  - id: openwiki-source-48b301e8506d048c06713b9b
    resource: repo://src/codegen/curated-overrides.ts
  - id: openwiki-source-afe159ca18bc45b761ba9ae1
    resource: repo://src/codegen/generate.ts
  - id: openwiki-source-5c4a546583d2298e36272a2e
    resource: repo://src/codegen/naming.ts
  - id: openwiki-source-2b68006c6421e01c95988dcc
    resource: repo://src/config.ts
  - id: openwiki-source-98396f2fbf8466b8b1bcb0a1
    resource: repo://src/http.ts
  - id: openwiki-source-26575b08947dd9e3faf7ec77
    resource: repo://src/keychain.ts
  - id: openwiki-source-a48aa494c09f7146771aa4d3
    resource: repo://src/prompts/index.ts
  - id: openwiki-source-19a209672808dbc8e8fb9bee
    resource: repo://src/resources/index.ts
  - id: openwiki-source-d9b845a7425932c3767a237e
    resource: repo://src/server.ts
  - id: openwiki-source-7a580268126b0612af1891da
    resource: repo://src/tools/destructiveGuard.ts
  - id: openwiki-source-431e7862365c20ef4dc94c0f
    resource: repo://src/tools/helpers.ts
  - id: openwiki-source-03082e32a7adbf02f0dfa7e2
    resource: repo://src/tools/registry.ts
  - id: openwiki-source-bc94c57fac060965a19cddcd
    resource: repo://src/tools/wrappers/index.ts
  - id: openwiki-source-3530a55b98bdac7af51e71b9
    resource: repo://src/utils/bearerAuth.ts
  - id: openwiki-source-802ad581431769e819a08862
    resource: repo://src/utils/logger.ts
  - id: openwiki-source-09d0a761149bbb78d46e800f
    resource: repo://tests/fixtures/tools-list.baseline.json
  - id: openwiki-source-11827d4a1cc8678517f81dd7
    resource: repo://tests/helpers/mcpHarness.ts
  - id: openwiki-source-11b6d302962c3769e4152016
    resource: repo://tests/integration/generatedTools.test.ts
  - id: openwiki-source-ca699f1272e8b9bf06ec92ae
    resource: repo://tests/integration/server.test.ts
  - id: openwiki-source-9bffbb45fdd42ee59f1d17fa
    resource: repo://tests/integration/toolsListBaseline.test.ts
  - id: openwiki-source-3710fa4e1b8cc4fbf656c147
    resource: repo://tests/integration/toolSmoke.test.ts
  - id: openwiki-source-6c08656cc9ff9f44ede6f6fa
    resource: repo://tests/integration/usageDocs.test.ts
  - id: openwiki-source-db32390890dd8d598191b592
    resource: repo://tests/unit/configEnv.test.ts
  - id: openwiki-source-1837295cfa40cea75f040e80
    resource: repo://tests/unit/mcpbManifest.test.ts
  - id: openwiki-source-ed56a1076506dd4ffb4274c0
    resource: repo://tests/unit/prompts.test.ts
  - id: openwiki-source-ae94fee9a9b62514c35d9392
    resource: repo://tests/unit/safeResourceRead.test.ts
  - id: openwiki-source-21e0395d38c4276a1d8937c6
    resource: repo://tests/unit/serverContract.test.ts
  - id: openwiki-source-fbadcd8591b65031efaaedce
    resource: repo://vitest.config.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-15T00:25:14.572Z" }
---

# Change recipes

Source of the human-facing version: `docs/CONTRIBUTING.md` ("Workflows"). This page adds the layers that the tests actually enforce. The package is `private: true` and is not published to npm, so the "shipped surface" is what an MCP client sees through `tools/list`, `resources/list` and `prompts/list`, plus the built `dist/` and the MCPB bundle.

Do not hand-edit generated OpenWiki pages. When a recipe's documentation changes, edit the source or the `docs/` file it points to and let OpenWiki regenerate this page.

## Before any recipe: internal versus shipped correctness

A passing unit test of a new `register*` function is not enough. Verify each of these:

1. The function is called from `buildServer` in `src/server.ts`.
2. The tool appears through the in-memory MCP client. `connectHarness` in `tests/helpers/mcpHarness.ts` builds the real server over the SDK's in-memory transport pair. Several integration tests use it (`toolSmoke`, `evals`, `lastSeenThreshold`, `toolsListSchemas`). `server.test.ts` builds its own in-memory pair instead.
3. `docs/USAGE.md` names the tool and every input parameter (`tests/integration/usageDocs.test.ts`).
4. The compatibility baseline still passes (`tests/integration/toolsListBaseline.test.ts`).

Only changes to build or packaging need `bun run build` or `bun run build:mcpb` (see [Build, release and CI](../delivery/build-release-and-ci.md)).

Registration order matters. `buildServer` installs the policy hooks before any tool is registered: `applyToolPolicy` applies `ACTION1_TOOLSETS` and makes every object input schema strict, and `instrumentToolCalls` wraps `tools/call` and `resources/read`. After that come the register calls, in this order: orgs, endpoints, templates, automations, execution, results, workflows, generated tools, wrappers, groups, raw request, resources, prompts. For the surface the hooks produce, see [Tool surface](../domain/tool-surface.md).

## Recipe 1: add a curated tool

A curated tool is one where the OpenAPI spec does not capture the full contract: a payload quirk, a workflow that spans several HTTP calls, or a transformation applied to the response.

1. Add the tool to an existing `src/tools/*.ts` file, or create a new file. Use a literal name with `server.registerTool("action1_<verb>_<resource>", ...)`. The name must be a literal string so the codegen scan can see it (`src/codegen/naming.ts`).
2. Compose the input from the shared shapes: `orgIdShape`, `formatShape`, `cursorInputShape`, `destructiveGuardShape` and `targetTypeShape` (`src/tools/helpers.ts`, `src/tools/destructiveGuard.ts`). Give every parameter a `.describe()`, because the description is what the model reads. Plain `z.object(shape)` is enough: `applyToolPolicy` makes it strict, so a misspelled argument fails validation instead of being dropped.
3. Wrap the handler in `runTool` so errors map to MCP tool errors. Build the payload first, then send it only through `runDestructive` (or `checkDestructiveGuard`) if the tool mutates. Set honest `annotations`: `readOnlyHint` is what `ACTION1_TOOLSETS=read` filters on.
4. Read Action1 record fields through `src/spec/entities.ts`, not with hand-written field names or enum literals. A field or enum the readers do not cover needs a path in `src/codegen/specContract.ts`, a reader that takes the spec name first, and `bun run codegen`. `tests/unit/specContract.test.ts` checks every used field against the spec. Build test records with `specExample` from `tests/helpers/specFixtures.ts`.
5. Call only documented spec paths. An undocumented path goes into `src/codegen/spec/known-undocumented-endpoints.json` with a reason (`tests/unit/curatedPaths.test.ts` enforces this).
6. Return the result through `jsonResult` or `pagedListResult` (see [Output and pagination](../domain/output-and-pagination.md)), with a permissive `.passthrough()` output schema.
7. Register the tool from its file's `registerXTools` function and call that function from `buildServer` in `src/server.ts`, after the policy hooks.
8. Run `bun run codegen`. The codegen scans every `.ts` file under `src/tools/` except `generated/` for literal tool names. A generated operation whose name collides with a curated name is skipped, not emitted. `tests/integration/generatedTools.test.ts` fails if the scan and the tools the server actually registers disagree. If you are replacing a generated operation, see Recipe 4.
9. Write unit tests under `tests/unit/`: the happy path and each error branch. `tests/unit/naming.test.ts` pins the `action1_<verb>_<resource>` rule and the curated-conflict flag.
10. Document the tool and each parameter in `docs/USAGE.md` (and in `docs/EXAMPLES.md` if useful). `docs/permissions.md` and `docs/_coverage_table.md` are generated; do not hand-edit them.
11. Validate with the narrowest command:

    ```bash
    bunx vitest run tests/integration/server.test.ts tests/integration/toolsListBaseline.test.ts tests/integration/generatedTools.test.ts tests/integration/usageDocs.test.ts tests/unit/naming.test.ts --reporter=dot
    ```

12. Escalate to `bun run test:security` if the tool mutates, accepts an org id or returns user data. The sweep tests (`tests/security/mutationSweep.test.ts`, `piiSweep.test.ts`, `rawRequestSweep.test.ts`) enumerate every registered tool through `listTools`, so a new tool is covered without a list edit. Run `bun run check` before opening a pull request.

Do not rename a shipped tool. Renaming breaks consumers and the baseline. Add a new tool instead. Additions are allowed by the baseline; removals, renames, new required inputs, changed baseline annotations and dropped output schemas fail it (`tests/fixtures/tools-list.baseline.json` is the v0.5.0 snapshot).

## Recipe 2: add a high-level wrapper

A wrapper composes one or more API calls into one tool, for example `cve_remediation_plan`, which joins vulnerabilities and missing updates.

1. Add a `register*` function to `src/tools/wrappers/index.ts` and list it in `registerWrapperTools` at the bottom of the same file. The wrappers there are read-only (`READONLY_ANNOTATIONS`). A mutating workflow belongs in a curated tool with the guard (Recipe 1).
2. Reuse `fingerprintQuery` and `pagedFetch` (`src/utils/cursor.ts`) and `listPageFetcher` for cursor paging. `fuzzyFind` is defined in the same file as the wrappers (a known smell).
3. Document the wrapper in `docs/USAGE.md` under "High-level wrappers".
4. Test in `tests/unit/wrappers.test.ts` and `tests/integration/specShapes.test.ts` (records built from spec schemas with `specExample`).
5. Validate:

    ```bash
    bunx vitest run tests/unit/wrappers.test.ts tests/integration/specShapes.test.ts tests/integration/usageDocs.test.ts --reporter=dot
    ```

## Recipe 3: add or change a resource or prompt

Resources expose read-only context that hosts can pre-fetch. Prompts are user-triggered workflows. Use a prompt when a workflow takes three or more tool calls and the user should not have to remember the order.

Resource:

1. Add a `server.registerResource(...)` block in `src/resources/index.ts`. Use a static URI `action1://<noun>`, or `new ResourceTemplate("action1://<noun>/{param}", ...)` for a templated one. A templated `orgId` that is `default` resolves through `ACTION1_ORG_ID` (`resolveOrgIdParam`).
2. Return the JSON through `safeResourceRead`. An upstream 404 becomes the SDK's resource-not-found error; any other failure becomes an InternalError carrying the upstream status and hint. A failed read is never returned as content.
3. Document the URI in the resource table in `docs/USAGE.md`.
4. Test with `tests/unit/safeResourceRead.test.ts`. Resource reads run under a request context (so their upstream calls honour the request signal) but emit no `tool_call` event.

Prompt:

1. Add a `server.registerPrompt(...)` block in `src/prompts/index.ts`. Define `argsSchema` as a Zod object whose arguments are strings. Prompts have no boolean or numeric arguments, so coerce inside the body if needed.
2. Keep the injection defences: cap each string argument (512 characters for identifiers, 8192 for script text), pass the value through `escapePromptInput`, emit the workflow steps before the `<<<USER INPUT BEGIN>>>` / `<<<USER INPUT END>>>` block, and default destructive steps to `dry_run=true`, waiting for an explicit "go".
3. Return `messages: [{ role: "user", content: { type: "text", text } }]`.
4. Document the prompt under "Slash-prompts" in `docs/USAGE.md`.
5. Test with `tests/unit/prompts.test.ts`, which includes the prompt-injection defence cases.

Removing or renaming a resource, a resource template, a prompt or a prompt argument breaks `tests/integration/toolsListBaseline.test.ts`. A new optional prompt argument is allowed; a new required one is not.

Validate:

```bash
bunx vitest run tests/unit/prompts.test.ts tests/unit/safeResourceRead.test.ts tests/integration/toolsListBaseline.test.ts --reporter=dot
```

## Recipe 4: override or skip a generated tool

The generator emits one tool per spec operation into `src/tools/generated/index.ts`. If one generated tool is wrong (for example, the spec misstates a parameter), use the override mechanisms in `src/codegen/curated-overrides.ts`. Prefer the simplest one that works.

1. Confirm the operationId in `src/codegen/spec/openapi.json` (`grep '"operationId"'`). Some operation ids are not what their path suggests.
2. Pick the mechanism:
   - `SKIP_OPERATION_IDS`: the generator does not emit the operation at all (`isSkipped` in `src/codegen/generate.ts`). Use it when a curated tool replaces the operation. Add a one-line reason as a comment.
   - `NAME_OVERRIDES`: replaces the heuristic tool name. Keys must be real operationIds; `assertNameOverridesMatchSpec` fails codegen on an unknown key. If the override collides with a curated name, the curated tool wins and the operation is skipped. Renaming a tool that already shipped is a breaking change; do not use an override to rename one.
   - `OPERATION_DESCRIPTION_HINTS`: prefixes the generated description with a cross-reference to a curated tool. Keys are checked by `assertDescriptionHintsMatchSpec`.
   - `READISH_OPERATION_IDS`: the reviewed allowlist of POST operations that get a generated tool without the destructive guard. The list is empty today. Every other POST, PUT, PATCH and DELETE operation becomes a destructive tool with confirm and dry-run (see [Destructive guard](../security/destructive-guard.md)).
3. If you skipped the operation, hand-curate the replacement in `src/tools/<area>.ts` and register it from `src/server.ts` (Recipe 1). Note the override in `docs/api-coverage.md`.
4. Run `bun run codegen`. It rewrites `src/tools/generated/index.ts` and the spec module `src/spec/generated.ts`. Commit both with the change. For a spec refresh, follow "Refreshing the snapshot" in `src/codegen/spec/SOURCE.md` instead (see [Codegen and spec](codegen-and-spec.md)).
5. Validate:

    ```bash
    bunx vitest run tests/unit/curatedOverridesAssertion.test.ts tests/unit/codegenGenerator.test.ts tests/unit/naming.test.ts tests/integration/generatedTools.test.ts --reporter=dot
    bun run spec:check
    ```

   The CI `codegen-roundtrip` job fails when the committed generated file is not what `bun run codegen` produces, so re-run codegen after the final edit.

## Recipe 5: add or change an environment variable

1. Add the key to `EnvSchema` in `src/config.ts` with a validator. Use the existing helpers: `flagEnv` for true/false flags, `minutesEnv` for minute values, `timeoutMsEnv` for millisecond budgets.
2. Add an `ENV_VARS` entry with its group (`required`, `recommended`, `optional` or `http`) and a one-line summary. `ENV_VARS` is typed against the schema keys, so a missing entry is a compile error. `--help` renders from this table.
3. Map the value into `AppConfig` and `loadConfig()` in `src/config.ts`.
4. Read it only through `loadConfig()`. Tools and the destructive guard never read `process.env` directly. One exception exists: `src/utils/logger.ts` reads `ACTION1_LOG_LEVEL` from `process.env` when the module loads, and `AppConfig` has no log-level field. A change to that variable must also be made in the logger.
5. Keep the documentation in step:
   - `.env.example`: `tests/unit/configEnv.test.ts` requires its key set to equal `ENV_VARS` (minus `ACTION1_KEYCHAIN`, which is macOS only).
   - README configuration table: `tests/unit/mcpbManifest.test.ts` requires it to list exactly the env vars the server reads.
   - `mcpb/README.md`: must name each non-HTTP variable the bundle does not expose.
6. If Claude Desktop should expose the variable, add a `user_config` field and an `mcp_config` env mapping in `mcpb/manifest.json`. The manifest test requires every mapped env var to reference a defined `user_config` field and every field to be used.
7. If it is a Keychain candidate, add it to `KEYCHAIN_KEYS` in `src/keychain.ts`. Today the list holds `ACTION1_BASE_URL`, `ACTION1_ORG_ID`, `ACTION1_CLIENT_ID`, `ACTION1_CLIENT_SECRET` and `MCP_HTTP_TOKEN`. These are only read when `ACTION1_KEYCHAIN` is on.
8. Validate:

    ```bash
    bunx vitest run tests/unit/config.test.ts tests/unit/configEnv.test.ts tests/unit/cli.test.ts tests/unit/mcpbManifest.test.ts --reporter=dot
    ```

   `tests/unit/cli.test.ts` covers the `--help` output. See [Configuration](../architecture/configuration.md) for how these settings are consumed.

## Recipe 6: change the guard, org scope or HTTP checks

This is the guarded-operation recipe. Policy comes from one function, `guardPolicy`, and the decision, the server instructions and the start-up warning all derive from it. Change the policy and its renderings together.

The guard order, as implemented in `src/tools/destructiveGuard.ts`:

1. `checkDestructiveGuard` first runs `assertMutationOrgScope` against the request, for previews as well as executions, so a preview never shows a request the server would refuse.
2. `decideDestructive` then applies, in order: `dry_run` defaults to `true`, so a call without `dry_run: false` only returns a preview; if execution is requested, `ACTION1_ALLOW_DESTRUCTIVE` must be on; an account operation additionally needs `ACTION1_ALLOW_ACCOUNT_OPS`; and `confirm: "YES"` is required unless `ACTION1_DESTRUCTIVE_AUTO_CONFIRM` is on.
3. Account operations are non-GET calls on the users, roles, `/me`, enterprise, organizations or subscription paths. Every non-GET `action1_raw_request` call counts as one too.
4. An allowed execution is recorded on the request context, and the client writes `destructive_executed` right before it sends the state-changing request, so a call that a later check aborts is not logged as executed.

Steps:

1. Change the policy in `guardPolicy`, the decision in `decideDestructive`, the refusal texts in `REFUSAL_TEXT`, or the account path rule (`ACCOUNT_PATH`, `isAccountOperation`), all in `src/tools/destructiveGuard.ts`.
2. Keep the renderings in step. `guardInstructions` feeds the server instructions built in `src/server.ts`, and `autoConfirmWarning` feeds the start-up warning. `tests/unit/serverContract.test.ts` checks that the instructions and the warning match the guard.
3. For org scope, change `src/tools/orgScope.ts` (`assertMutationOrgScope`), or `assertOrgAllowed` and `resolveOrgId` in `src/config.ts`. Note that `ACTION1_ALLOW_ENTERPRISE_OPS` changes which enterprise-wide mutations are allowed while the allowlist is set.
4. For HTTP checks, the order on `/mcp` in `src/http.ts` is part of the security contract: rate limit and Host/Origin check (`app.use("/mcp", rateLimit, checkHostAndOrigin)`), then `requireBearer`, then the 1 MB JSON body parser. The bearer comparison is in `src/utils/bearerAuth.ts`. See [Runtime and transports](../architecture/runtime-and-transports.md).
5. Every destructive tool's unit tests must keep asserting that the guard fires in four configurations: no env, no confirm, dry run, and the happy path.
6. Validate the guard:

    ```bash
    bunx vitest run tests/unit/destructiveGuard.test.ts tests/unit/serverContract.test.ts tests/security/destructiveGuard.matrix.test.ts tests/security/orgAllowlist.test.ts tests/security/rawRequestSweep.test.ts --reporter=dot
    ```

    For HTTP changes, add `tests/integration/httpTransport.test.ts`, `tests/integration/httpEntry.test.ts` and `tests/integration/httpModernProtocol.test.ts`.
7. Escalate to `bun run test:coverage` when you touch a module with a per-file floor. `vitest.config.ts` sets floors for `src/tools/destructiveGuard.ts`, `src/tools/orgScope.ts`, `src/tools/raw.ts`, `src/http.ts`, `src/utils/pii.ts` and `src/client/retry.ts`. Also run `bun run test:security`. For the guard's design see [Destructive guard](../security/destructive-guard.md).

## Recipe 7: change a payload builder

Payload builders produce the request bodies for script and policy actions. See [Script execution](script-execution.md).

1. Update the builder in `src/payloads/*` (`policyInstance.ts`, `windowsPowerShell.ts`, `macOsBash.ts`, `shared.ts`, or `groupContents.ts`).
2. Update its matching test: `tests/unit/policyInstance.payload.test.ts`, `windowsPowerShell.payload.test.ts`, `macOsBash.payload.test.ts`, or `groupContents.payload.test.ts`.
3. Live behaviour can only be confirmed manually against a sacrificial endpoint. Unit tests check the body, not the Action1 response.
4. Validate:

    ```bash
    bunx vitest run tests/unit/policyInstance.payload.test.ts tests/unit/windowsPowerShell.payload.test.ts tests/unit/macOsBash.payload.test.ts tests/unit/groupContents.payload.test.ts --reporter=dot
    ```

## Scope boundaries

Do not hand-edit these generated or pinned files:

- `src/tools/generated/index.ts` and `src/spec/generated.ts` (written by `bun run codegen`).
- `docs/permissions.md` and `docs/_coverage_table.md`. Regenerate them with `node scripts/generate-permissions-table.mjs` and `node scripts/regenerate-coverage-table.mjs`.
- `tests/fixtures/tools-list.baseline.json`, the v0.5.0 snapshot. Regenerate it only deliberately, with `scripts/tools-list-snapshot.mjs`.
- `dist/`, which is build output.

Other rules the repository enforces:

- Use `log` from `src/utils/logger.ts`, never `console.log`. Stdout is reserved for MCP.
- Do not put review finding ids in code or docs (`tests/unit/noReviewReferences.test.ts`).
- Keep customer identifiers and `.env` values out of commits and commit messages. `docs/CONTRIBUTING.md` describes the pre-commit secret scan.
- `tests/unit/docsConsistency.test.ts` checks that Markdown links and anchors resolve and that `docs/_coverage_table.md` is current. Run it after any docs change.

Before opening a pull request, run the full gate:

```bash
bun run check   # lint with 0 warnings, typecheck of source and tests, format check, all tests
```

`bun run build` only compiles; it does not run the checks. For the test categories and what each guards, see [Test strategy](../testing/test-strategy.md). For how these recipes fit the generated-tool pipeline, see [Codegen and spec](codegen-and-spec.md).
