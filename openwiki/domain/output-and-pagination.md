---
type: Domain Overview
title: Output shaping, size budgets and cursor pagination
description: "How tool results are built and kept under host limits: jsonResult and pagedListResult, Markdown vs JSON rendering, per-item compaction, byte budgets, and the fingerprinted cursor protocol (pagedFetch) shared by curated and generated list tools."
tags: [pagination, cursor, output, size-limits, markdown]
openwiki:
  roles: [domain, architecture]
  change_kinds: [public-api, output-format, pagination]
  source_paths: [src/tools/helpers.ts, src/tools/results.ts, src/constants.ts, src/utils/capOutput.ts, src/utils/cursor.ts, src/utils/markdownTable.ts, src/utils/csv.ts, src/utils/filterOutput.ts, src/utils/format.ts, src/client/pagination.ts, src/tools/generated/runtime.ts, src/tools/wrappers/index.ts, src/tools/endpoints.ts, src/server.ts]
  symbols: [jsonResult, pagedListResult, cappedListResult, cappedListResultFromStream, compactItem, compactionNote, capItemList, capItemStream, fitToByteBudget, pagedFetch, buildCursor, parseCursor, resolveCursor, fingerprintQuery, renderMarkdownTable, sanitizeCsvFormulas, filterEndpointResultDetails, runGenerated, CHARACTER_LIMIT, WIRE_LIMIT_BYTES, RESPONSE_BYTE_BUDGET]
  test_paths: [tests/unit/pagedListResult.test.ts, tests/unit/cursor.test.ts, tests/unit/capOutput.test.ts, tests/unit/capOutputLinear.test.ts, tests/unit/compactItem.test.ts, tests/unit/markdownTable.test.ts, tests/unit/pagination.test.ts, tests/unit/runtime.test.ts, tests/unit/filterOutput.test.ts, tests/integration/listCorrectness.test.ts, tests/performance/cap.test.ts, tests/performance/boundedState.test.ts, tests/security/csvSanitize.test.ts]
  invariants: ["A serialised tool result (text plus structuredContent) stays under RESPONSE_BYTE_BUDGET (900 000 bytes).", "Every paged list result reports count, has_more and next_cursor, with or without cursor.", "next_cursor always resumes at the first item not yet returned; a cursor is accepted only when its fingerprint matches the one computed from the same query arguments (the tool name is not hashed).", "A malformed or foreign cursor throws CursorError and never restarts at offset 0."]
  validation_commands: ["bunx vitest run tests/unit/pagedListResult.test.ts tests/unit/cursor.test.ts tests/unit/capOutput.test.ts tests/integration/listCorrectness.test.ts --reporter=dot"]
verified:
  - by: openwiki/0.7.2
    at: 2026-11-30T08:07:29.008Z
sources:
  - id: openwiki-source-75569c81ce4e884f75adc3b1
    resource: repo://src/client/pagination.ts
  - id: openwiki-source-dda9830742b9d312e36561cf
    resource: repo://src/constants.ts
  - id: openwiki-source-d9b845a7425932c3767a237e
    resource: repo://src/server.ts
  - id: openwiki-source-b19eb5a275851ae1eaa9c493
    resource: repo://src/tools/endpoints.ts
  - id: openwiki-source-c23b37f990e16d1487b7004b
    resource: repo://src/tools/generated/runtime.ts
  - id: openwiki-source-431e7862365c20ef4dc94c0f
    resource: repo://src/tools/helpers.ts
  - id: openwiki-source-5f002c89f01fa3e095bf01a7
    resource: repo://src/tools/results.ts
  - id: openwiki-source-bc94c57fac060965a19cddcd
    resource: repo://src/tools/wrappers/index.ts
  - id: openwiki-source-81c5eec2239ee33bb30ad7c3
    resource: repo://src/utils/capOutput.ts
  - id: openwiki-source-fdd8ea0ff02a49c1a5f0e28d
    resource: repo://src/utils/csv.ts
  - id: openwiki-source-db56024c892dbeb7f590ae79
    resource: repo://src/utils/cursor.ts
  - id: openwiki-source-d2c77ba93d5e962c7e56f401
    resource: repo://src/utils/filterOutput.ts
  - id: openwiki-source-89dc85ba92f46e136518a015
    resource: repo://src/utils/format.ts
  - id: openwiki-source-015562b460ab140827e3395f
    resource: repo://src/utils/markdownTable.ts
  - id: openwiki-source-752af3e8ae99b28dea76be0d
    resource: repo://tests/integration/listCorrectness.test.ts
  - id: openwiki-source-5e9b57864d2f0869e0658715
    resource: repo://tests/performance/cap.test.ts
  - id: openwiki-source-077a1ae40685362af676a172
    resource: repo://tests/security/csvSanitize.test.ts
  - id: openwiki-source-69b90e7f0bdf9956d26eaa62
    resource: repo://tests/unit/capOutput.test.ts
  - id: openwiki-source-a2343bff5d3f9676a4633f09
    resource: repo://tests/unit/compactItem.test.ts
  - id: openwiki-source-fd493bf70a1caf582d17f6fe
    resource: repo://tests/unit/cursor.test.ts
  - id: openwiki-source-d289295101e27132e67e7758
    resource: repo://tests/unit/markdownTable.test.ts
  - id: openwiki-source-8661c0c01ad7da9353bfeee6
    resource: repo://tests/unit/pagedListResult.test.ts
generated: { by: "openwiki/0.7.2", at: "2026-11-30T08:07:29.008Z" }
---

# Output shaping, size budgets and cursor pagination

MCP hosts reject tool results above roughly 1 MB, and hosts differ in what they show: some render only `structuredContent` to the user, others feed only the `content[].text` block to the model. All result building therefore goes through `src/tools/helpers.ts` and a small set of utilities. Tools should not hand-roll `{ content: [...] }` for data results.

## Budgets (`src/constants.ts`)

| Constant | Value | Meaning |
|---|---|---|
| `CHARACTER_LIMIT` | 25 000 | row budget of one Markdown table render (counted in JavaScript string length) |
| `WIRE_LIMIT_BYTES` | 400 000 | default cap on the *items list* portion, used by `capItemList`, `capItemStream` and `pagedFetch` |
| `RESPONSE_BYTE_BUDGET` | 900 000 | whole serialised result (text + structured, UTF-8 bytes), enforced in `jsonResult` and used as the JSON budget of `pagedListResult` |
| `COMPACT_STRING_CEILING` | 400 | per-string ceiling for `compactItem` |
| `MAX_LIST_LIMIT` | 50 000 | max `limit` input of the cursor list input shape (`cursorInputShape`); some tools set a tighter local limit |
| `DEFAULT_PAGE_SIZE` | 200 | page size of `paginate` in `src/client/pagination.ts`; `pagedFetch` hard-codes 200 as its default page size |

`shrinkResult` keeps 2 000 bytes (`NOTE_RESERVE_BYTES`) free below `RESPONSE_BYTE_BUDGET` for the `truncation_note` it adds afterwards.

## Result building

```mermaid
flowchart TD
  items["upstream items"] --> cmp["compactItem unless verbose"]
  cmp --> cap["capItemList / capItemStream (WIRE_LIMIT_BYTES)"]
  cap --> pl["pagedListResult: shorten to what the format can carry, set next_cursor"]
  pl --> jr["jsonResult: redactSecretKeys, optional redactPii, markdown table or compact JSON"]
  jr --> sz{"over RESPONSE_BYTE_BUDGET?"}
  sz -- yes --> sh["shrinkResult: fitToByteBudget + truncation_note"]
  sz -- no --> out["CallToolResult"]
  sh --> out
```

*Caption: the order of shaping steps for a list result. Single objects skip compaction and paging and go straight to `jsonResult`.*

- **`jsonResult(value, structured, format)`** masks credential-shaped keys on both channels and PII when `ACTION1_REDACT_PII` is on (see [Redaction and audit](../security/redaction-and-audit.md)). Without an explicit format it picks Markdown for any object with an `items` array and compact JSON otherwise. The text block is always populated: a Markdown table or `JSON.stringify` without indentation, so text-only hosts still see the data. If the serialised result exceeds `RESPONSE_BYTE_BUDGET`, it falls back to `shrinkResult`.
- **`shrinkResult`** runs `fitToByteBudget` against `RESPONSE_BYTE_BUDGET - 2 000`. It tries six shrink levels, from strings of 65 536 characters and arrays of 5 000 elements down to 64 characters and 3 elements. Cut strings carry a visible `…(+N chars truncated)` marker, and a `truncation_note` is added to both channels. If even the smallest level does not fit, the result is a minimal object with only the note, and `items: []` and `count: 0` when the structure had an item list.
- **`cappedListResult`** (a complete in-memory list) and **`cappedListResultFromStream`** (a paginated source consumed through `capItemStream`, which keeps only what fits while still counting the rest) serve non-cursor lists. Both always emit `total` (the full length), `count`, and `truncated` when records were dropped, and both apply `compactItem` unless `verbose` is true. The cap is `WIRE_LIMIT_BYTES`, so the items portion stays near 400 KB.
- **`compactItem`** truncates every string longer than 400 characters (the marker is `…(+N chars truncated)`). It also replaces the structurally heavy fields `additional_actions`, `EULA_text`, `binary_id`, `file_name` and `internal_notes` with a placeholder such as `[truncated: N items]` or `[truncated: nested object]`. It is idempotent: an already-compacted string is left alone. The fields `script_text`, `description`, `security_CVE`, `summary`, `details` and `notes` get the same string rule explicitly.
- **`compactionNote(items, verbose)`** adds the compaction hint only when a compaction marker is present in the returned items. It names the `verbose` parameter only for tools that have it (`verbose === false`); for tools without the parameter it suggests fetching a single record by id.
- **Errors** are built with `errorResult` and `actionableError`. `runTool` maps `Action1ApiError` to its tool error text, `ZodError` to a list of offending paths with a correction hint, and `AbortError` to a retry hint. Everything else becomes `errorResult(err.message)`. See [Action1 client](../architecture/action1-client.md) for the upstream side.

### Markdown rendering

`renderMarkdownTable` (`src/utils/markdownTable.ts`) turns `{items: [...]}`, `{data}`, `{results}`, `{rows}` or a bare array into a table:

- Up to 8 columns (`MAX_COLUMNS`). Columns present in every row come first, with `id`-like and `name`-like keys sorted to the front. Columns not shown are named in a `_Columns not shown: ..._` line that points at `response_format="json"`.
- Each cell is at most 200 characters (`MAX_CELL`). Timestamp fields are converted by `formatHumanCell` / `formatTimestamp` (`src/utils/format.ts`) from Action1's `YYYY-MM-DD_HH-MM-SS` format to `YYYY-MM-DD HH:MM:SS UTC`. Values that do not parse pass through unchanged.
- Rows are added until the row budget (`CHARACTER_LIMIT` minus room reserved for the trailer and metadata) would be exceeded. At least one row is always rendered, so a paginated caller always makes progress. Rows that did not fit produce a `_..., N more rows omitted ..._` line. The result reports `rows` (rendered) and `totalRows`.
- `escapePipes` defuses Markdown and HTML in attacker-controlled cell values: backslash, `&`, `|`, backtick, `[`, `]`, `*`, `_`, `~`, `#`, `<` and `>` are escaped, and CR and LF become spaces. Escaping order matters: the backslash comes first.
- Every top-level field other than the item list is printed below the table as a `key: value` line, with `count`, `total`, `has_more` and `next_cursor` first. The `next_cursor` value is printed in full, because a shortened cursor cannot be used. String values have line breaks collapsed. Upstream envelope fields such as `total_items` and `next_page` appear the same way. `maybeRenderMarkdownTable` is exported but has no caller in `src`.
- An empty list renders as `_No items._` followed by the metadata lines.

## List results (`pagedListResult`)

`pagedListResult(result, format, verbose, extra)` (`src/tools/helpers.ts`) is the single output path for cursor-paginated lists. Its default format is Markdown. It shortens the page to what the chosen format can carry and moves `next_cursor` to the first item not returned:

- **Markdown:** it repeatedly renders the table and reduces `k` (the number of items on the page) to the number of rows actually rendered, until the table shows every row of the page. Text-only hosts therefore never lose rows silently.
- **JSON:** `fitItemsToWire` finds the largest `k` whose full serialised result (text plus structured) fits `RESPONSE_BYTE_BUDGET`, starting from a per-item cost estimate and verifying with the real serialisation.

`resumeAfter(k)` (from `pagedFetch`) gives the cursor that continues right after the first `k` items. `has_more` becomes true when the page was shortened or the upstream has more. In that case the `note` says to call again with `cursor` set to `next_cursor` (`MORE_DATA_NOTE`), and the `note:` line appears in the Markdown text.

The `total` policy has two parts. A terminal page carries the real walk total only when the cursor chain carried a running count. Earlier pages may carry `total_estimate` as an upstream estimate, and they omit `total` when no estimate is known. `extra` fields (for example `dropped_unparseable_timestamps`) are added to both channels.

The output schemas in `src/tools/helpers.ts` (`listOutputShape`, `cursorListOutputShape`) are passthrough objects. `has_more` and `next_cursor` are optional in `cursorListOutputShape`, because a non-cursor call of a generated tool returns no cursor fields.

## Cursor protocol (`src/utils/cursor.ts`)

- **Wire format:** base64 of a JSON object `{ from, q?, n? }`. `from` is the upstream offset of the next raw record to examine. `q` is a 16-hex fingerprint. `n` is the number of items already returned by earlier calls of the walk, which lets the final page report the real `total`.
- **Fingerprint:** `fingerprintQuery` hashes the JSON of the query with `undefined` values, `cursor` and `limit` removed and keys sorted, using SHA-256 truncated to 16 hex characters. The tool name is not part of the hash. Curated tools pass a hand-picked argument set: for example `action1_search_endpoints` uses `orgId`, `query`, `fields` and `mode`, and `action1_audit_log_search` uses its time and substring filters. Generated tools hash `{ path, query }` with pagination keys removed (`limit`, `from`, `auto_paginate`). `response_format` is not in either set, so switching formats mid-walk is allowed. Changing `limit` mid-walk is also allowed.
- **Validation:** `parseCursor` decodes a cursor and accepts a missing `q` or `n`, so older cursors still parse. It rejects a `from` that is negative or fractional. `resolveCursor` throws `CursorError` for an unparseable cursor ("Invalid cursor ...") and for a fingerprint mismatch ("Cursor fingerprint mismatch ..."). Both messages tell the agent what to do. A cursor is checked only when the caller passes one. `pagedFetch` never restarts at offset 0 on a bad cursor.
- **`pagedFetch(fetchPage, opts)`** walks upstream pages of `{from, limit}` and accumulates items (optionally filtered and projected) until one of four things happens: the next record would exceed the byte cap (`capBytes`, default `WIRE_LIMIT_BYTES`, counted in UTF-8 bytes with a running counter), `maxItems` is reached, `maxPages` is reached, or the upstream is exhausted. The result carries `next_cursor` (`null` when exhausted), `has_more`, `count`, `resumeAfter`, and `total` only for an exhausted walk whose cursor chain carried a count. `total_estimate` is set for a non-exhausted, unfiltered walk that started at 0.
- **Filters keep upstream positions.** The `filter` option is applied to raw records, and the cursor advances over every scanned record. A filtered walk therefore neither skips nor repeats matches across calls. The test suite checks this across page sizes, byte caps and `maxItems`.
- **Oversize records.** A single record larger than the cap is replaced by a `__truncated_item` placeholder (keeping its `id` when present) and the walk moves on, so no call returns an empty page forever. The result then carries a note that the record must be fetched through its get-by-id tool.
- **Upstream termination** is decided by `pageHasMore` in `src/client/pagination.ts`, in this order: an explicit `has_more`, `hasMore`, `next_page` or cursor-like hint wins; otherwise `total_items` or `total` is compared with the offset after the page; otherwise a page shorter than the requested limit is the last one. `envelopePage` adapts one upstream response for every cursor walk, curated and generated.
- **Server contract.** The server instructions (`src/server.ts`) tell the model that every list tool with a `cursor` argument returns `count`, `has_more` and `next_cursor` on every call, that it must call again with `cursor: <next_cursor>` while `has_more` is true, and that a cursor is valid only with the same arguments. Those instructions are the model-facing half of this protocol.

## Generated list tools (`runGenerated`)

`src/tools/generated/runtime.ts` is hand-written, and codegen does not touch it. `runGenerated` covers three routes for GET tools:

1. **Cursor or auto-pagination** (`cursor` given, or `auto_paginate`). It calls `pagedFetch` with `fingerprintQuery({ path, query })` and returns through `pagedListResult`. The caller's `limit` becomes `maxItems`, and the upstream page size is `min(limit, 200)`. `from` becomes the start offset. Items pass through `compactItem` unless `verbose` is true.
2. **Single upstream page of a paginated tool** (`paginated: true`, no cursor). The page is compacted and cut by `capItemList`. `has_more` is true when the cap cut the page, the envelope says more exists, or the caller's `limit` cut it. `next_cursor` is `from + returned`, so the cursor resumes after the rows that were actually returned, and the result goes through `pagedListResult`. This assumes the upstream honours `from`, which the code does not check. Without that, the next page could repeat or skip records.
3. **Other responses.** A non-paginated array goes through `cappedListResult`. Other objects go through `jsonResult`. A caller `limit` applies to these responses too: `total` becomes the upstream length and a `limit` note is added.

Before any call, `runGenerated` runs `assertSafeApiPath` and `assertPayloadOrgsAllowed`, and it wraps mutating operations in `runDestructive` ([Destructive guard](../security/destructive-guard.md)).

## Curated list tools and their filters

- `action1_list_endpoints`, `action1_search_endpoints` and the wrapper lists (installed software, recurring schedules, audit log search) build their fingerprints from their own arguments, use `pagedFetch` with `listPageFetcher`, and return through `pagedListResult`. Client-side filters (endpoint search substring, software name, schedule flags, audit user, event and time window) run inside `pagedFetch` through `filter`, not inside the fetch callback. That is what keeps the cursor on upstream positions.
- `action1_audit_log_search` sets `maxPages` to `AUDIT_SEARCH_MAX_PAGES` (10), so one call scans at most ten upstream pages and then returns `has_more` with a cursor. When a time window is active, records whose timestamp cannot be parsed are dropped and counted, and the count is returned as `dropped_unparseable_timestamps` on both channels.
- `action1_endpoints_summary` and similar `*_summary` tools stream the whole walk through the upstream iterator and keep only counters. They do not return a cursor, and they are the preferred answer for pure counts.
- `action1_report_export` in `json` mode streams rows through `capItemStream`, so `total` stays exact while only the rows that fit are returned. In `csv` mode see [CSV exports](#csv-exports-and-formula-safety) below.

## Filtering and status output

- `filterEndpointResultDetails` (`src/utils/filterOutput.ts`) builds the output of `action1_get_automation_output`. It keeps only description lines that are not Action1 status markers. A marker is a line that starts with `Starting`, `Waiting` or `Completed` and is followed by a colon or nothing. The return value holds `output` (the kept lines joined by newlines), `rawDescriptions` (every description) and `skippedStatusLines`. The raw list is included only when `include_raw` is set (`src/tools/results.ts`).

## CSV exports and formula safety

`action1_report_export` with `format: "csv"` (`src/tools/wrappers/index.ts`) passes the export through `sanitizeCsvFormulas` (`src/utils/csv.ts`). That function prefixes a single quote to any cell whose first non-whitespace character is `=`, `@`, tab or CR, or a `+` or `-` that is followed by a letter or formula-like character. Numbers, negative values and phone numbers pass through. Quoted cells are handled, but embedded CRLF inside a cell is out of scope. The sanitized CSV is cut to 400 000 characters (`CSV_CAP`) by string slicing, not by the byte budget, and the payload reports `content_bytes` as that string length and `sanitized: "csv-formula-prefix-applied"`. This path does not paginate rows, so a large CSV is truncated with a note that points to `format='json'` with `limit`.

## Change guidance

- **New list tool:** spread `...cursorInputShape`, `...formatShape` and `cursorListOutputShape` into the schemas. Build a `fingerprintQuery` over the filter arguments only (not `cursor`, `limit` or `response_format`), call `pagedFetch` with that fingerprint, and return through `pagedListResult`. Do not paginate just to count; add a `*_summary`-style tool instead.
- **Changing budgets or Markdown rendering:** run `tests/performance/cap.test.ts` and `tests/unit/markdownTable.test.ts`. The performance guards count serialised characters and cell reads instead of wall-clock time, so they stay stable on slow runners.
- **Changing the cursor encoding** breaks cursors still in flight. Keep `parseCursor` tolerant of cursors without `q` or `n`, as the current code is.
- **Changing the fingerprint input set** invalidates in-flight walks for that tool, since the fingerprint is compared on each call.
- **Not usually needed:** `bun run test:coverage` or the e2e suite, for changes limited to this page's utilities.

## Focused tests

- `tests/unit/cursor.test.ts`: wire round trip, fingerprint stability and exclusions, `CursorError` cases, byte-cap chains, filter and `maxItems` behaviour, oversize placeholders, and linear-work guards.
- `tests/unit/pagedListResult.test.ts`: the total policy, Markdown pages that never lose rows, and JSON pages that stay under `RESPONSE_BYTE_BUDGET`.
- `tests/unit/markdownTable.test.ts`: escaping, the omitted-rows and omitted-columns lines, `next_cursor` printed in full, and every top-level field printed.
- `tests/unit/capOutput.test.ts` and `tests/unit/compactItem.test.ts`: `capItemList`, `capItemStream`, `fitToByteBudget`, `compactItem` and its idempotency.
- `tests/integration/listCorrectness.test.ts`: the real tool path through the in-memory MCP transport. Markdown chains read `next_cursor` from the text block alone and must return every row exactly once. Garbage cursors and cursors from another filter must fail with `isError`.
- `tests/performance/cap.test.ts`: linear-work guards for capping and rendering.
- `tests/security/csvSanitize.test.ts` and `tests/security/csvSanitizeAdversarial.test.ts`: the CSV formula defence.
