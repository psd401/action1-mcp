---
type: Workflow
title: Script execution, reboot, deploy and wait workflows
description: "End-to-end flow of script, reboot, template deploy and execute-and-wait calls: endpoint probe and platform resolution, OS-routed payloads for Windows PowerShell and macOS Bash, the destructive guard, the POST with its created-despite-400 read-back, and the wait and poll path."
tags: [scripts, automation, powershell, bash, reboot, deploy, polling, workflow]
openwiki:
  roles: [workflow, domain]
  change_kinds: [lifecycle, payloads, destructive-operations]
  source_paths: [src/tools/actionParams.ts, src/tools/startAction.ts, src/tools/execution.ts, src/tools/workflows.ts, src/tools/results.ts, src/tools/destructiveGuard.ts, src/client/action1Client.ts, src/client/retry.ts, src/client/endpointInfo.ts, src/payloads/windowsPowerShell.ts, src/payloads/macOsBash.ts, src/payloads/policyInstance.ts, src/payloads/shared.ts, src/utils/osDetect.ts, src/utils/lastSeen.ts, src/utils/filterOutput.ts, src/spec/entities.ts]
  symbols: [checkActionParams, orgIdFromActionPath, ActionParamsError, startAction, buildScriptRequest, resolveScriptPlatform, probeEndpoint, startedJobResult, extractInstanceId, createdDespite400, waitForInstance, fetchFilteredOutput, progressReporter, announceStart, buildWindowsPowerShellPayload, buildMacOsBashPayload, buildSimplePolicyPayload, detectPlatform, isEndpointActuallyOnline, filterEndpointResultDetails, isTerminalAutomationStatus, checkDestructiveGuard]
  test_paths: [tests/unit/actionParams.test.ts, tests/integration/actionParams.test.ts, tests/unit/execution.test.ts, tests/unit/windowsPowerShell.payload.test.ts, tests/unit/macOsBash.payload.test.ts, tests/unit/policyInstance.payload.test.ts, tests/unit/osDetect.test.ts, tests/unit/lastSeen.test.ts, tests/unit/filterOutput.test.ts, tests/integration/workflows.test.ts, tests/integration/runScriptFleetwide.test.ts, tests/integration/lastSeenThreshold.test.ts, tests/integration/cancellation.test.ts, tests/integration/policy.test.ts]
  invariants: ["The start POST is sent with retry:false in startAction; a start is never re-sent after it may have reached Action1.", "Group targets require an explicit os; a single endpoint's OS is detected and an explicit os must match.", "Only final automation statuses end polling; Running at 100 percent keeps being polled.", "Errors after the start carry the instance id and tell the model not to re-run.", "A create POST that fails with HTTP 400 naming an automation instance is read back once and never re-sent."]
  validation_commands: ["bunx vitest run tests/unit/execution.test.ts tests/integration/workflows.test.ts tests/unit/windowsPowerShell.payload.test.ts tests/unit/macOsBash.payload.test.ts --reporter=dot"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-15T00:25:14.572Z
sources:
  - id: openwiki-source-1bed0292ee828a19c8d44595
    resource: repo://src/client/action1Client.ts
  - id: openwiki-source-b3342dbe1e064519cc96a352
    resource: repo://src/client/endpointInfo.ts
  - id: openwiki-source-2439814640a450f8dbc01cd3
    resource: repo://src/client/retry.ts
  - id: openwiki-source-014043e5deb4b15f92d0837b
    resource: repo://src/codegen/spec/known-undocumented-endpoints.json
  - id: openwiki-source-5a36cc4a28f6a9eb2becd2b1
    resource: repo://src/payloads/macOsBash.ts
  - id: openwiki-source-43d17faf96a6e6481bc19e2b
    resource: repo://src/payloads/windowsPowerShell.ts
  - id: openwiki-source-5d4022d3c3be800b134fa63c
    resource: repo://src/spec/entities.ts
  - id: openwiki-source-bd9885c367ac61a0f6e7a108
    resource: repo://src/tools/actionParams.ts
  - id: openwiki-source-7a580268126b0612af1891da
    resource: repo://src/tools/destructiveGuard.ts
  - id: openwiki-source-3868e73bbe88ea64abc33344
    resource: repo://src/tools/execution.ts
  - id: openwiki-source-921ee6d6cbca27cd392ff6ff
    resource: repo://src/tools/startAction.ts
  - id: openwiki-source-76a2a3a057e0fb193f48a6b3
    resource: repo://src/tools/workflows.ts
  - id: openwiki-source-d2c77ba93d5e962c7e56f401
    resource: repo://src/utils/filterOutput.ts
  - id: openwiki-source-23eddd8c3e30319c58853d91
    resource: repo://src/utils/lastSeen.ts
  - id: openwiki-source-b6647f1a9ab43b6968e272a0
    resource: repo://src/utils/osDetect.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-15T00:25:14.572Z" }
---

# Script execution, reboot, deploy and wait workflows

This is the highest-risk path in the repo: it creates actions that run code, reboot, or change software on managed endpoints. Consult it before touching `src/tools/execution.ts`, `src/tools/startAction.ts`, `src/tools/workflows.ts`, or any `src/payloads/*` builder. The guard semantics live in [Destructive guard](../security/destructive-guard.md); HTTP retry and error semantics in [Action1 client](../architecture/action1-client.md); output filtering in [Output and pagination](../domain/output-and-pagination.md).

Three entry shapes share one start path:

| Shape | Tools | Platform step | Waits for result |
| --- | --- | --- | --- |
| Script tools | `action1_run_powershell`, `action1_run_bash_macos`, `action1_run_script` | Fixed (PowerShell or Bash) or resolved from the endpoint | No, returns the instance id |
| Template tools | `action1_reboot_endpoint`, `action1_deploy_update`, `action1_deploy_package`, `action1_uninstall_program`, `action1_run_data_collection` | None (no OS routing) | No |
| Execute and wait | `action1_execute_and_wait` (`mode` `script` or `template`) | Resolved for `script`; probed and detected for `template` | Yes, polls to a final status and returns filtered output |

`action1_wait_for_automation` and the result readers in `src/tools/results.ts` only read existing instances; they never start one.

## Start path for the script and template tools

`runScript` in `src/tools/execution.ts` and the reboot and template tools call `startAction` (`src/tools/startAction.ts`). The order is fixed:

1. **Resolve the platform (script tools only).** `resolveScriptPlatform` handles two cases:
   - `target_type: "EndpointGroup"`: the caller must pass `os` (`windows` or `macos`). A group has no single OS and no single endpoint to probe, so no upstream call is made.
   - A single endpoint: `probeEndpoint` does one GET through `fetchEndpointInfo` (`src/client/endpointInfo.ts`). The canonical `/endpoints/managed/{org}/{id}` path is used; a 403 or 404 falls back to scanning the managed endpoint list. The connectivity check (see below) runs unless `skip_connectivity_check` is set. `detectPlatform` then decides the OS. Linux and unknown endpoints are refused with a hint to use the matching template or direct tool. An explicit `os` that contradicts the detected OS is refused.

   Because the preview body depends on the OS, **a dry run of a script tool makes this GET**, and so does a dry run of `action1_execute_and_wait` (both modes). Group targets make no endpoint GET at all.
2. **Build the request.** `buildScriptRequest` is the only OS switch. Windows goes to `POST /policies/instances/{org}` through `buildWindowsPowerShellPayload`; macOS goes to `POST /automations/instances/{org}` through `buildMacOsBashPayload`. Unset minutes fall back to the configured defaults. Template tools build their body with `buildSimplePolicyPayload` (`src/payloads/policyInstance.ts`) and use the policies path. The exact payload fields are pinned by `tests/unit/windowsPowerShell.payload.test.ts` and `tests/unit/macOsBash.payload.test.ts`; do not treat this page as the field contract.
3. **Check action params.** `startAction` calls `checkActionParams` (`src/tools/actionParams.ts`) before the guard whenever the path is an action create. It validates `deploy_package` (package and version shape, and each version against the live software repository, one GET per distinct package), `uninstall_program` and `run_script` shapes. Other templates, including `run_powershell`, `reboot`, `deploy_update` and `run_data_collection`, pass through unchecked. Problems throw `ActionParamsError`, so a dry run reports them and nothing is sent.
4. **Guard, then POST.** `startAction` calls `runDestructive`, which runs the guard (`checkDestructiveGuard`, see [Destructive guard](../security/destructive-guard.md)). A dry run or refusal returns there, with the redacted preview of the exact request. An execution runs the template-specific `beforePost` hook (only reboot uses it), then `client.request(..., { method: "POST", retry: false })`.
5. **Read the instance id.** `startedJobResult` reads `id` or `instance_id` through `extractInstanceId`. When neither is a string, the result is an error (`no_instance_id`, body masked) instead of a success with an undefined id.

Successful script and template calls return `instance_id`, the raw response, and any extra fields such as `platform`. They do not poll; use `action1_wait_for_automation` or `action1_execute_and_wait` for the outcome.

## Execute and wait (`action1_execute_and_wait`)

`registerWorkflowTools` in `src/tools/workflows.ts` has its own copy of the start sequence. It shares the platform helpers, `buildScriptRequest`, `checkActionParams`, `createdDespite400` and the poll helpers with `startAction`, but it calls `checkDestructiveGuard` directly and issues its own POST.

```mermaid
sequenceDiagram
  participant M as Model
  participant T as Tool handler
  participant C as Action1Client
  participant A as Action1 API
  M->>T: execute_and_wait (script or template)
  T->>C: GET endpoint detail (probe)
  C->>A: GET /endpoints/managed/org/endpoint
  A-->>C: endpoint record
  T->>T: resolve OS and connectivity, abort if offline or unsupported
  T->>T: checkActionParams, dry run included
  T->>T: checkDestructiveGuard (dry_run or refused returns here)
  T->>C: POST create instance (no retry:false, see below)
  C->>A: POST /policies/instances or /automations/instances
  alt HTTP 400 names the created run
    T->>C: GET /automations/instances/org/run id (once)
    C->>A: GET
  end
  A-->>T: instance id
  T->>T: audit action_started, announce start (progress 0)
  loop until terminal status or timeout_seconds
    T->>C: GET /automations/instances/org/instance id
    C->>A: GET
    A-->>T: status and percent_completed
    T-->>M: progress notification per poll (only with progressToken)
  end
  T->>C: GET endpoint-results details for the endpoint
  C->>A: GET
  T-->>M: instance_id, platform, status, filtered output
```

*Caption: the guard runs after the pre-flight GET and the parameter check and before the POST; the poll loop runs only after a usable instance id exists, and every later failure names that id.*

Behaviour the diagram does not show:

- **Script mode targets a single endpoint.** The tool passes no `target_type` to `buildScriptRequest`, so group fan-out is available only through `action1_run_script`.
- **Template mode probes too.** The probe and connectivity check run for `template` mode as well, but the detected platform is only reported; Linux and unknown endpoints are not refused for templates.
- **The start POST uses the client's default retry policy.** Unlike `startAction`, the call does not pass `retry: false`. `Action1Client` decides retries by method: for a POST only HTTP 429 and network failures that happened before the request was sent are retried (`shouldRetry` in `src/client/action1Client.ts`). A 5xx or a timeout after the send is not retried, so the action still cannot start twice from a retry.
- **Audit.** `action_started` is logged with the instance id before the first poll. The client writes `destructive_executed` immediately before the first send of a guarded state-changing request.

## Created-despite-400 read-back

Action1 sometimes answers a create POST with HTTP 400 and the body `automation instance with id=<id> not found`, after it has created and started that run (seen 2026-11-16). `createdDespite400` in `startAction.ts` handles this for both paths:

- It applies only to a 400 whose body matches that message, and only to a three-segment create path (`/policies/instances/{org}` or `/automations/instances/{org}`). Stop, schedule and other longer paths are not read back.
- It performs one GET of `/automations/instances/{org}/{runId}`, always on the automations path even for a policy create. If the returned id matches, the run is treated as created.
- The POST is never re-sent.
- A cancelled call is re-thrown, so cancellation is not reported as a 400.

The outcome differs by caller:

- `startAction` (script and template tools): a created run returns a success result with the `CREATED_DESPITE_400_WARNING` warning. An inconclusive read-back returns an error that names the run id and says it may have started.
- `action1_execute_and_wait`: a created run continues into the poll loop, and the result carries the same warning. An inconclusive read-back returns an error with the same may-have-started note.

## Failure handling

| Situation | Result | Source of truth |
| --- | --- | --- |
| Endpoint offline or last_seen stale, no skip | Abort before the POST; the message suggests `skip_connectivity_check` (for reboot the hint also says the reboot would queue until the next check-in) | `probeEndpoint`, `isEndpointActuallyOnline` |
| Linux or unknown OS in a script tool | Refused before the guard | `resolveScriptPlatform` |
| Group target without `os` | Refused with no upstream call | `resolveScriptPlatform` |
| Explicit `os` contradicts detected OS | Refused before the guard | `resolveScriptPlatform` |
| Param or repository version problem | `ActionParamsError` listing every problem; nothing sent | `checkActionParams` |
| Dry run, refusal, or org scope failure | Preview or refusal; no POST | `checkDestructiveGuard` |
| Start rejected with another 4xx | `execute_and_wait` returns the error and says nothing started; `startAction` surfaces the error | `startAction`, `workflows.ts` |
| Start 5xx, timeout or reset after the send | `execute_and_wait` appends "the action may have started" and points to `action1_list_recent_automations`; `startAction` rethrows the error without that note | `workflows.ts`, `startAction.ts` |
| Create 400 naming the run | Read back once; success with warning, or error naming the run as possibly started | `createdDespite400` |
| Success response without a usable id | Error `no_instance_id` (script and template tools) or an error telling the caller not to re-run blindly (`execute_and_wait`) | `startedJobResult`, `workflows.ts` |
| Poll or output failure after the start | Error that names the instance id and says not to re-run | `workflows.ts` |
| Poll timeout | `Action1TimeoutError` with the last status; the run continues on the server | `waitForInstance` |

Two cautions follow from this table. The `startAction` path does not add the "may have started" note to non-400 failures, so a caller that sees a bare error after the send must check with `action1_list_recent_automations` before retrying. And `execute_and_wait` duplicates the POST and error mapping instead of calling `startAction`, so a change to one must be mirrored in the other (a known drift risk listed in the [Backlog](../quickstart.md#backlog)).

## Polling and output

- `waitForInstance` GETs `/automations/instances/{org}/{id}` once per iteration and stops only on a status that `isTerminalAutomationStatus` accepts (`AUTOMATION_TERMINAL_STATUSES` in `src/spec/entities.ts`). A Running instance at 100 percent is still polled.
- The deadline is checked only at the top of the loop, and the wait sleeps a full interval without clamping to the deadline. `timeout_seconds` can therefore be exceeded by up to one interval.
- Progress: when the request carries `_meta.progressToken`, `announceStart` sends progress 0 with the instance id right after the start, and `progressReporter` sends one notification per poll. Both are best effort; a failed notification does not fail the wait.
- Output: after a terminal status, `fetchFilteredOutput` reads the endpoint-results details for the endpoint and `filterEndpointResultDetails` strips lifecycle status markers.
- `action1_wait_for_automation` is read-only and idempotent. It takes an optional `endpoint_id` for output, and its error text tells the caller to call it again with the same instance id.

## Reboot and template tools

- **Reboot** (`action1_reboot_endpoint`) builds a `reboot` template body and runs the connectivity probe in `beforePost`, after the guard. A dry run therefore makes no endpoint GET. The probe is skipped for groups and when `skip_connectivity_check` is set. The reason given is that a reboot sent to an offline endpoint queues and fires at the next check-in, possibly days later.
- **Deploy, uninstall, data collection** (`action1_deploy_update`, `action1_deploy_package`, `action1_uninstall_program`, `action1_run_data_collection`) use `registerTemplateTool`: build a policy body, then `startAction`. They do no OS routing and no connectivity probe. `action1_deploy_update` passes the repository version through unchanged and does not get the live version check, which `checkActionParams` applies only to `deploy_package`.

## Change guidance

- **New payload field or template tool**: change the builder in `src/payloads`, update its payload test (`*.payload.test.ts` pins the required fields), then `tests/integration/policy.test.ts` and `tests/integration/workflows.test.ts`. Template tools register through `registerTemplateTool` in `execution.ts` and must keep the guard shape and destructive annotations.
- **Start-path changes**: change `startAction` and `execute_and_wait` together. The created-despite-400 handling, the retry choice and the may-have-started wording differ between them on purpose, so each change needs a test in `tests/unit/execution.test.ts` or `tests/integration/workflows.test.ts`.
- **Never add retries to a start POST.** Anything that issues a state-changing request must still go through the guard so `destructive_executed` is logged.
- **Policies path**: `/policies/instances/{org}` is not in the pinned spec; `src/codegen/spec/known-undocumented-endpoints.json` lists it as undocumented. Re-test against a live tenant before changing the Windows path.
- **New status handling**: edit `src/spec/entities.ts` (spec names first) and `tests/integration/specShapes.test.ts`.
- **Connectivity logic**: `tests/unit/lastSeen.test.ts` covers Action1's non-ISO `last_seen` format; threshold behaviour is in `tests/integration/lastSeenThreshold.test.ts`.
- Live verification of payload changes is manual (sacrificial endpoint); no automated test reaches a real tenant.

## Focused tests

- `tests/unit/execution.test.ts`: OS routing to the policies and automations paths, Linux refusal, stale-connectivity abort and skip, dry-run behaviour for reboot and group targets, the `os` mismatch refusal, and the created-despite-400 read-back outcomes.
- `tests/integration/workflows.test.ts`: progress and instance-id announcements, the instance id in post-start errors, rejected 4xx versus may-have-started 5xx starts, and the created-despite-400 cases for `action1_execute_and_wait`.
- `tests/integration/runScriptFleetwide.test.ts`: the group flow from the fleetwide prompt, preview with no upstream call and then one POST on execution.
- `tests/unit/windowsPowerShell.payload.test.ts` and `tests/unit/macOsBash.payload.test.ts`: payload contracts for each platform.
