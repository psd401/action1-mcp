---
type: Workflow
title: Codegen and pinned spec
description: "How the pinned Action1 OpenAPI snapshot is verified by SHA and weekly drift check, how the generator turns it into committed tools and spec-contract tables, the conditions under which it aborts without writing, and the refresh procedure."
tags: [codegen, openapi, spec, generated-tools, drift]
openwiki:
  roles: [workflow, architecture]
  change_kinds: [codegen, generated-artifacts, spec-refresh]
  source_paths: [src/codegen/generate.ts, src/codegen/naming.ts, src/codegen/curated-overrides.ts, src/codegen/zodEmit.ts, src/codegen/outputSchema.ts, src/codegen/specContract.ts, src/codegen/connectors.ts, src/codegen/spec/openapi.json, src/codegen/spec/openapi.sha256, src/codegen/spec/SOURCE.md, src/codegen/spec/known-undocumented-endpoints.json, src/tools/generated/index.ts, src/tools/generated/runtime.ts, src/spec/generated.ts, src/spec/entities.ts, scripts/fetch-spec.mjs, .github/workflows/spec-drift.yml, .github/workflows/ci.yml]
  symbols: [SKIP_OPERATION_IDS, READISH_OPERATION_IDS, NAME_OVERRIDES, OPERATION_DESCRIPTION_HINTS, deriveToolNames, extractCuratedToolNames, resolveContract, classifyOperation, unsupportedReason, checkSha, GENERATED_TOOL_MANIFEST, GENERATED_SKIPPED_OPERATIONS, SPEC_USAGE]
  test_paths: [tests/unit/specSha.test.ts, tests/unit/codegenGenerator.test.ts, tests/unit/naming.test.ts, tests/unit/curatedOverridesAssertion.test.ts, tests/unit/specContract.test.ts, tests/unit/curatedPaths.test.ts, tests/unit/fetchSpec.test.ts, tests/unit/outputSchemas.test.ts, tests/unit/paramZod.test.ts, tests/unit/generatedManifest.test.ts, tests/integration/generatedTools.test.ts, tests/integration/toolsListBaseline.test.ts, tests/unit/permissionsTable.test.ts, tests/unit/docsConsistency.test.ts]
  invariants: ["Never edit src/tools/generated/index.ts or src/spec/generated.ts by hand; regenerate with bun run codegen.", "Spec, openapi.sha256 and generated index.ts are committed together; the CI codegen-roundtrip job regenerates and fails on any diff.", "Every POST/PUT/PATCH/DELETE operation becomes a destructive-guarded tool unless listed in READISH_OPERATION_IDS (currently empty).", "Operations the runtime cannot send correctly (non-JSON body, required request headers) are emitted as tools that return an error."]
  validation_commands: ["bun run codegen && git diff --exit-code src/tools/generated src/spec", "bunx vitest run tests/unit/specSha.test.ts tests/integration/generatedTools.test.ts tests/unit/specContract.test.ts --reporter=dot"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:06:28.275Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-dab4e0117b5c63e86e697957
    resource: repo://.github/workflows/spec-drift.yml
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-1546dc8b419dc049a778c681
    resource: repo://scripts/build-mcpb.sh
  - id: openwiki-source-b92d10f5d8a203c18b046f9f
    resource: repo://scripts/fetch-spec.mjs
  - id: openwiki-source-1fe12dda086dfe7200d49432
    resource: repo://scripts/live-shape-check.mjs
  - id: openwiki-source-48b301e8506d048c06713b9b
    resource: repo://src/codegen/curated-overrides.ts
  - id: openwiki-source-afe159ca18bc45b761ba9ae1
    resource: repo://src/codegen/generate.ts
  - id: openwiki-source-5c4a546583d2298e36272a2e
    resource: repo://src/codegen/naming.ts
  - id: openwiki-source-294de97d528e77ed1623c14e
    resource: repo://src/codegen/outputSchema.ts
  - id: openwiki-source-014043e5deb4b15f92d0837b
    resource: repo://src/codegen/spec/known-undocumented-endpoints.json
  - id: openwiki-source-10748015042498b6980fb426
    resource: repo://src/codegen/spec/openapi.sha256
  - id: openwiki-source-927c1be0d80c1b4bf7acf126
    resource: repo://src/codegen/spec/SOURCE.md
  - id: openwiki-source-5a1f02b2d32cc01ffcab8981
    resource: repo://src/codegen/specContract.ts
  - id: openwiki-source-20f43e376356cefe2feba518
    resource: repo://src/codegen/zodEmit.ts
  - id: openwiki-source-dda9830742b9d312e36561cf
    resource: repo://src/constants.ts
  - id: openwiki-source-5d4022d3c3be800b134fa63c
    resource: repo://src/spec/entities.ts
  - id: openwiki-source-60cd73ae8e9550acef935155
    resource: repo://src/tools/generated/index.ts
  - id: openwiki-source-c23b37f990e16d1487b7004b
    resource: repo://src/tools/generated/runtime.ts
  - id: openwiki-source-92cfd97f220c8f63785e2cac
    resource: repo://src/tools/raw.ts
  - id: openwiki-source-03082e32a7adbf02f0dfa7e2
    resource: repo://src/tools/registry.ts
  - id: openwiki-source-11b6d302962c3769e4152016
    resource: repo://tests/integration/generatedTools.test.ts
  - id: openwiki-source-9bffbb45fdd42ee59f1d17fa
    resource: repo://tests/integration/toolsListBaseline.test.ts
  - id: openwiki-source-5faa4bd061a361d1a0665b72
    resource: repo://tests/security/orgAllowlist.test.ts
  - id: openwiki-source-ca5f8d1f38d54293eccbedf9
    resource: repo://tests/security/pii.test.ts
  - id: openwiki-source-840f0ad54eff7c8028ec9379
    resource: repo://tests/unit/codegenGenerator.test.ts
  - id: openwiki-source-6119dd5aaac8c489cd009d16
    resource: repo://tests/unit/specContract.test.ts
  - id: openwiki-source-0f6c2d3f869d103fcec24c55
    resource: repo://tests/unit/specSha.test.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:06:28.275Z" }
---

# Codegen and pinned spec

The Action1 API has well over a hundred operations. Plain CRUD is generated from the spec; quirky multi-step workflows are hand-written [curated tools](../domain/tool-surface.md). Action1 publishes its OpenAPI spec only inside the Swagger UI bundle, so the project vendors a pinned snapshot (`src/codegen/spec/openapi.json`) and commits code generated from it. A spec change therefore appears as a reviewable diff, and the pin makes the generator's input explicit.

The workflow has four parts: the pinned snapshot and its SHA, a weekly read-only drift check, the generator and its abort rules, and the refresh procedure that ties them together.

```mermaid
flowchart LR
  ui["Action1 Swagger UI bundle"] -->|"fetch-spec.mjs --fetch"| cand["openapi.candidate.json (git-ignored)"]
  cand -->|"move + shasum"| spec["openapi.json + openapi.sha256"]
  ui -->|"fetch-spec.mjs --check, weekly"| drift{"live SHA = pin?"}
  spec --> drift
  spec --> gen["generate.ts (bun run codegen)"]
  ov["curated-overrides.ts"] --> gen
  cur["curated tool names in src/tools (not generated/)"] --> gen
  con["specContract.ts"] --> gen
  gen -->|"all checks pass"| idx["src/tools/generated/index.ts"]
  gen -->|"all checks pass"| sg["src/spec/generated.ts"]
  rt["src/tools/generated/runtime.ts (hand-written)"] -.->|"imported by index.ts, never written"| idx
```

*Caption: `index.ts` and `spec/generated.ts` are generator output and are only written when every check passes. `runtime.ts` is hand-written and not generated; codegen never writes it.*

## The pinned snapshot

- `src/codegen/spec/openapi.json` is the vendored spec, pretty-printed by `scripts/fetch-spec.mjs` and not otherwise normalised. `src/codegen/spec/openapi.sha256` holds the lowercase SHA-256 of that file with no trailing newline.
- `src/codegen/spec/SOURCE.md` records provenance: the Swagger UI source, the JS asset name, extraction date, snapshot stats and the SHA. It must agree with the pin; `tests/unit/specSha.test.ts` checks that the SHA and the path and operation counts in `SOURCE.md` match the file.
- The generator checks the pin before doing anything else. `checkSha()` in `generate.ts` compares `openapi.sha256` with the actual hash of `openapi.json` and throws on mismatch, with the message that the spec changed and the pin must be updated explicitly and never auto-updated.
- The SHA is embedded in the header of both generated files. `specSha.test.ts` asserts that `src/tools/generated/index.ts` contains the pinned value, so a SHA bump without regeneration fails the unit suite.
- Other tests read the same file directly, so a refresh affects them too: the PII key derivation in `tests/security/pii.test.ts`, the account-path checks in `tests/security/orgAllowlist.test.ts`, and the `tests/integration/toolsListBaseline.test.ts` compatibility guard.

## Package scripts

The workflow runs through these `package.json` scripts (re-read from the `scripts` block):

| Script | Command | Role |
|---|---|---|
| `codegen` | `tsx src/codegen/generate.ts` | Regenerates `src/tools/generated/index.ts` and `src/spec/generated.ts` from the pinned spec. |
| `spec:fetch` | `node scripts/fetch-spec.mjs --fetch` | Writes the live spec to the git-ignored `openapi.candidate.json`. Never touches the pin. |
| `spec:check` | `node scripts/fetch-spec.mjs --check` | Read-only drift check. This is the command the weekly workflow runs. |
| `live:shapes` | `node scripts/live-shape-check.mjs` | Owner-only check of the record shapes a real tenant returns. It is not part of the refresh procedure and CI does not run it. |
| `test` | `vitest run` | Full test suite, run in step 5 of the refresh procedure. |

`live:shapes` sends one token request and GET requests only, each with a small `limit`, and writes an anonymised report (key paths, enum-like values and timestamp formats, never record values) to the git-ignored `live-shape-report.json`. It exists to answer whether a live tenant returns the shape the spec describes. It does not change the pin or the generated files.

## Drift detection (weekly, read-only)

- `.github/workflows/spec-drift.yml` runs on a schedule (`cron: "17 6 * * 1"`, Mondays at 06:17 UTC) and on manual `workflow_dispatch`. Its only permission is `contents: read`.
- The job checks out the repository, sets up Node 24 and runs `node scripts/fetch-spec.mjs --check`. The script uses Node built-ins only, so no package install is needed.
- `--check` fetches the live Swagger UI, extracts the spec literal from the `assets/index-*.js` bundle, serialises it the same way the pinned file was written and hashes the result. It exits:
  - `0` when the live SHA equals the pin;
  - `1` on drift, printing the pinned and live SHA plus a summary of added, removed and changed operations and schemas;
  - `2` when the page cannot be fetched or parsed.
- Before comparing, `--check` prints the status of each entry in `known-undocumented-endpoints.json` against the live spec. A listed endpoint that now appears in the spec is flagged for review.
- The workflow never refreshes anything. A red run is the signal to run the refresh procedure below.

## Refresh procedure

The full steps are in `SOURCE.md`. In order:

1. `bun run spec:fetch` writes `openapi.candidate.json` and prints its SHA and stats. The pinned `openapi.json` is never touched by `--fetch`.
2. Review the candidate, then move it over `openapi.json`.
3. Write the new SHA to `openapi.sha256` (lowercase hex, no newline).
4. `bun run codegen`. This fails on stale overrides or name collisions; fix them and re-run.
5. `bun run test`, which includes the guard sweep over every destructive tool and the tools/list baseline.
6. Update `SOURCE.md` (asset name, date, stats, SHA, notable changes), regenerate derived docs with `scripts/generate-permissions-table.mjs` and `scripts/regenerate-coverage-table.mjs`, and review the diff of `src/tools/generated/index.ts`.
7. Commit the spec, SHA, generated files and docs together.

Never update the SHA without regenerating. Spec refreshes change many tools at once, so they warrant the full test suite (see [Test Strategy](../testing/test-strategy.md)).

## Generator contract (`src/codegen/generate.ts`)

Run with `bun run codegen` (`tsx src/codegen/generate.ts`). It reads the pinned spec, the overrides, the curated tool sources and `specContract.ts`, and writes two files:

- `src/tools/generated/index.ts` is generator output. It contains one `register_<operationId>` function per emitted operation, a `registerGeneratedTools` function, and the exported `GENERATED_TOOL_MANIFEST` (one entry per emitted tool) and `GENERATED_SKIPPED_OPERATIONS` (operations left out because a curated tool of the same name covers them). Consumers: `src/tools/registry.ts` removes generated names from the `curated` toolset, and `src/tools/raw.ts` builds its org-path check from both lists.
- `src/spec/generated.ts` holds `SPEC_ENUMS` and `SPEC_FIELDS`, the enum values and property names the curated readers use.

Both outputs are formatted with the repository's Prettier config so that the CI round trip matches the committed files.

### Abort conditions (nothing is written)

The generator computes everything in memory first. It throws, writes nothing, and exits 1 when:

- the spec's SHA does not match `openapi.sha256`;
- a `NAME_OVERRIDES` or `OPERATION_DESCRIPTION_HINTS` key is not an operationId in the spec, or a `READISH_OPERATION_IDS` key is not a POST operation (`curated-overrides.ts` assertions, run in `describe()`);
- a generated tool name cannot be shortened to the 64-character limit (`TOOL_NAME_MAX` in `src/constants.ts`) by the abbreviation table;
- two emitted tools end up with the same name;
- a path in `specContract.ts` no longer resolves in `components.schemas`, which is checked by `resolveContract` before the outputs are written.

A name that collides with a curated tool is not an abort. Those operations are skipped and recorded in `GENERATED_SKIPPED_OPERATIONS`, and the curated tool wins.

## Which operations become tools

- Only `GET`, `HEAD`, `POST`, `PUT`, `PATCH` and `DELETE` operations with an operationId are considered. Operations on `SKIP_OPERATION_IDS` are dropped entirely and appear in neither manifest. That list holds `oauth2_token` (handled by `TokenProvider`) and `endpoints_groups_groupId_contents_post` (replaced by curated group tools, since the generated version could not send the array body).
- Read-only means `GET` or `HEAD`. Every other method is destructive. `classifyOperation` never looks at the title or summary, so a misleading title cannot remove the guard.
- `READISH_OPERATION_IDS` is the only exception: a reviewed allowlist of POST operations that get no destructive guard. It is empty today, and each entry must be justified and covered by the integration test.
- Destructive tools get `confirm` (literal `"YES"`) and `dry_run` inputs, and `destructiveHint: true` (see [Destructive Guard](../security/destructive-guard.md)). All four annotations are always set explicitly.
- Operations the runtime cannot send correctly are still emitted, so tools/list stays complete, but their handler returns an error. `unsupportedReason` flags a request body that is not JSON (for example `application/octet-stream`) or any required request header. The generated description begins with "Not supported by this server".

## Naming and overrides

- Tool names are verb-first `action1_<verb>_<resource>`, derived from method and path by `deriveToolNames` in `naming.ts`. Namespace segments (`all`, `managed`, `custom`) are transparent. Conflicts are resolved in three passes: a parent qualifier on the colliding names, then an HTTP-method suffix on whatever still collides. A remaining duplicate aborts the run.
- `NAME_OVERRIDES` replaces the heuristic name for one operationId, including the `action1_` prefix. The override is checked for a curated collision after it is applied.
- `OPERATION_DESCRIPTION_HINTS` prepends a sentence to a generated description that points the agent at a curated sibling.
- Curated names come from scanning every `.ts` file under `src/tools/` except `generated/` for literal `server.registerTool("action1_…")` and `name: "action1_…"` patterns (`extractCuratedToolNames`). Non-literal registrations are invisible to this scan; `tests/integration/generatedTools.test.ts` checks that the scanned set equals the curated tools the real server registers, so a missed registration fails the test rather than causing a duplicate-name crash at startup.

## Input and output schemas

- Request bodies and parameters become Zod source (`zodEmit.ts`). Objects are loose, so undocumented fields pass through. Constraints such as `minItems`, `minimum`, `pattern` and `format` are not enforced. Nesting is capped at `MAX_BODY_DEPTH` (2); deeper levels become `z.unknown()` or plain records. PATCH bodies drop top-level `required`. A string enum that contains `{placeholder}` values is emitted as a free-form string, because those values stand for caller-supplied ids.
- `limit` and `from` are typed as integers (`limit` within `[1, MAX_LIST_LIMIT]`). A tool gets `auto_paginate` and `cursor` only when the operation has both paging parameters and the response is not single-object or ok-status.
- Output schemas (`outputSchema.ts`) are chosen from the 200 (or 201) response: `cursorListOutputShape`, `listOutputShape`, `singleObjectOutputShape` or `okStatusOutputShape`. Non-JSON responses are forced to single or ok-status. The response contributes only top-level property names, all optional and typed `z.unknown()`, so a spec inaccuracy cannot make a real response fail validation. Destructive tools add the dry-run preview fields.

## Spec contract and undocumented endpoints

- `specContract.ts` lists every spec path the curated readers depend on: enum sources (`SPEC_ENUM_SOURCES`) and entity field sources (`SPEC_FIELD_SOURCES`). It resolves `$ref`, `allOf`, `oneOf` and `anyOf` before reading properties or enum values.
- The readers in `src/spec/entities.ts` record every field and enum value they use in `SPEC_USAGE`. `tests/unit/specContract.test.ts` checks each recorded entry against `components.schemas` in the pinned spec. A renamed field or changed enum therefore fails the test instead of producing wrong output. To add a field, add it to `specContract.ts`, run codegen, then use it in a reader.
- Curated tools may call paths the spec does not document, such as `POST /policies/instances/{orgId}` (a legacy alias) and the per-endpoint `GET …/vulnerabilities` path. Each must be listed in `src/codegen/spec/known-undocumented-endpoints.json`. `tests/unit/curatedPaths.test.ts` enforces the list in both directions, and `--check` reports the status of each entry.

## Runtime boundary

`src/tools/generated/runtime.ts` is hand-written and shared by every generated tool. It is not generated: `bun run codegen` writes only `index.ts` in that directory. Changes to behaviour that applies to every generated tool (paging, the destructive guard call, error mapping) belong in `runtime.ts`, and generated handlers call into it through `runGenerated`. Changes to which tools exist, their names, schemas or descriptions belong in the generator or overrides, followed by regeneration.

## Licence and packaging

The vendored spec is Action1's work and is not covered by the project's MIT licence (see `NOTICE`). `SOURCE.md` states that it is vendored unchanged and that the project is unofficial. The codegen directory is excluded from the published package by `"!dist/codegen"` in `package.json` `files`. The MCPB bundle script (`scripts/build-mcpb.sh`) also leaves `dist/codegen/` out of the server it stages, so a codegen-only change does not alter the bundled runtime and `bun run build:mcpb` is not needed to validate it.

## Failure modes to expect

| Symptom | Cause | Where it is caught |
|---|---|---|
| `Spec SHA mismatch` at codegen | `openapi.json` changed without a pin update | `checkSha()` before any output |
| `Stale NAME_OVERRIDES keys` or `Stale OPERATION_DESCRIPTION_HINTS keys` | Operation renamed or removed in the spec | Codegen assertions |
| `Duplicate generated tool name` | Two operations resolve to the same name after the three passes | `describe()` |
| `Spec contract: … does not resolve` | A field or enum path was removed upstream | `resolveContract` |
| CI `codegen-roundtrip` failure | Generated files or spec SHA not committed after a change | `.github/workflows/ci.yml` |
| Spec-drift run is red | Live Action1 spec differs from the pin | `scripts/fetch-spec.mjs --check` exit 1 |
| Spec-drift run is red with exit 2 | Swagger UI layout or fetch failed | `fetch-spec.mjs` exit 2; check the page before assuming drift |

## Tests that matter

- `tests/unit/specSha.test.ts`: the pin, the SHA in the generated header and the counts in `SOURCE.md`.
- `tests/unit/codegenGenerator.test.ts`: classification, title normalisation, unsupported-operation reasons and Zod emission.
- `tests/integration/generatedTools.test.ts`: the manifest covers every spec operation once (emitted, skipped or curated); every mutating operation is destructive unless reviewed as read-ish; the curated-name scan matches the registered tools; a guard sweep proves destructive tools preview by default and refuse `dry_run=false` without `ACTION1_ALLOW_DESTRUCTIVE`, all without a network call.
- `tests/unit/specContract.test.ts` and `tests/unit/curatedPaths.test.ts`: the spec contract and the undocumented-endpoint list.
- `tests/unit/fetchSpec.test.ts`: the extractor and drift summary, offline.
- `tests/integration/toolsListBaseline.test.ts`: a compatibility guard for existing MCP consumers. Additions pass; removed or renamed tools, new required inputs and dropped output schemas fail.

## Change guidance

| Intent | Edit | Check |
|---|---|---|
| Rename, skip or describe one generated tool | `src/codegen/curated-overrides.ts` (comment why), then `bun run codegen` | `tests/unit/curatedOverridesAssertion.test.ts`, `generatedTools.test.ts`, `toolsListBaseline.test.ts` (renames break consumers) |
| Change how every generated tool behaves | `src/tools/generated/runtime.ts` (hand-written) | `tests/unit/runtime.test.ts`, `tests/unit/generatedMutationRetry.test.ts`, `generatedTools.test.ts` |
| Change emitted code shape | `generate.ts`, `zodEmit.ts` or `outputSchema.ts`, then regenerate | `tests/unit/codegenGenerator.test.ts`, `paramZod.test.ts`, `outputSchemas.test.ts`, `specSha.test.ts` |
| Read a new spec field | `specContract.ts` and `src/spec/entities.ts`, then regenerate | `tests/unit/specContract.test.ts` |
| Adopt a new spec | Refresh procedure above | `bun run test`; CI `codegen-roundtrip` (`bun run codegen` then `git diff --exit-code`) |

Escalate to the full `bun run test` for spec refreshes and generator changes, because they change many tools at once. See [Change Recipes](./change-recipes.md) for the general procedure.
