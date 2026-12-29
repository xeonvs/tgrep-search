# Agent Instructions

This repository publishes an instruction-only, public tgrep skill. Keep the canonical skill platform-neutral and free of private paths, credentials, local indexes, binaries, telemetry, hooks, MCP servers, and automatic installation behavior.

Use `PLANS.md` as active execution state. The canonical source is `skill/tgrep-search/`; the generated marketplace bundle is `plugins/tgrep-search/` and must be byte-identical in skill content. Validate package structure and public-content hygiene before a push or release.
## Planning

Use a concise entry in `PLANS.md` for bounded changes. Read-only work needs no entry. Reassess on scope changes. Before dependent edits or a likely pause, confirm that the record preserves exact requirements, constraints, ordered obligations and the next action. Replace superseded decisions when requirements change and distinguish requested, implemented, verified and user-accepted state. On recovery reconcile with primary evidence before repeating any action.

For an explicit full-plan mandate, an approved plan, scaffolding, workflow migration, approved documentation restructuring, publication or high risk, materialize a complete schema v2 plan as the first write on that route. Retain an existing formal plan for this task. Run the workflow's `plan_lifecycle.py check --require-active --repo-root .` and confirm semantic coverage before implementation. Close formal plans through the lifecycle after verification. Reconcile concise entries in place.
