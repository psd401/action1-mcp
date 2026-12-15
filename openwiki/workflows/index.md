# Files

- [Change recipes for recurring extension seams](change-recipes.md) - Evidence-backed recipes for adding or changing a curated tool, wrapper, resource, prompt, generated-tool override, environment variable, guard policy, payload builder or HTTP check, with the full change surface, focused tests and escalation conditions.
- [Codegen and pinned spec](codegen-and-spec.md) - How the pinned Action1 OpenAPI snapshot is verified by SHA and weekly drift check, how the generator turns it into committed tools and spec-contract tables, the conditions under which it aborts without writing, and the refresh procedure.
- [Script execution, reboot, deploy and wait workflows](script-execution.md) - End-to-end flow of script, reboot, template deploy and execute-and-wait calls: endpoint probe and platform resolution, OS-routed payloads for Windows PowerShell and macOS Bash, the destructive guard, the POST with its created-despite-400 read-back, and the wait and poll path.
