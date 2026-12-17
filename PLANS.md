# Execution Plans

plan_schema_version: 2

Use this file for active, blocked, ready-for-closure, or recently completed
execution work. Preserve the repository's completed release record below.

## Active Plan: Tgrep Search 1.2.0

Status: active
Owner: root
Last Updated: 2026-12-17

### Goal

Audit instructions, cover 1.2.8 through 1.3.2 including streamed partial results, file-granular limits, excerpts, pattern selection, reconciliation and managed collection. Test Homebrew tgrep 1.3.2 in disposable CLI, server and linked worktree scenarios. Expose the approved logo in Claude.

### Plan Origin

plan_mode_approved

### Requested Scope

Audit instructions, cover 1.2.8 through 1.3.2 including streamed partial results, file-granular limits, excerpts, pattern selection, reconciliation and managed collection. Test Homebrew tgrep 1.3.2 in disposable CLI, server and linked worktree scenarios. Expose the approved logo in Claude. Complete coordinated publication, native updates in both clients, acceptance on the delivered packages, and scoped post-release cleanup.

### Requirement Traceability

| Requirement | Complete outcome | Source | Work queue | Acceptance or validation | Status |
| --- | --- | --- | --- | --- | --- |
| REQ-001 | Audited instructions, tested functionality, compatible Claude icon and verified Action pins | approved plan | WQ-01 | Local tests, client validation and reviewed package diff | done |
| REQ-002 | Immutable releases and local delivery | approved plan | WQ-02 | Security, exact candidate CI, source parity, archive and enabled installs | in_progress |
| REQ-003 | Delivered client checks and scoped cleanup | user choices | WQ-03 | Claude card, installed target scenarios and final inventory | pending |

### Explicit Non-Goals

- Public directory submission, global model configuration, migration of real user projects, history rewrites and scheduled monitoring.

### Constraints

- Self-review every commit and review the combined change before pushing. Run final public-tree and redacted Gitleaks checks. Preserve unrelated work, released tags, downloads, CI records and installed plugins.
- Root coordinates integration. Independent workers use bounded inputs and GPT-6.2 Sol. Keep ordinary roles on Sol and Luna. Escalate to Astra by user selection or consent only. Respect model exclusions and prior agent opt-ins.

### Inputs And Sources

- User-approved December release plan and follow-up decisions.
- https://learn.chatgpt.com/docs/models and https://learn.chatgpt.com/docs/long-running-work
- https://github.com/microsoft/tgrep/compare/v1.2.7...v1.3.2
- https://code.claude.com/docs/en/plugins/manifest-reference

### User Decisions And Answers

- Test on disposable copies. Inspect the actual custom marketplace in Claude Code and report its rendering separately from directory validation.
- After verification remove available completed-run logs older than 30 days, temporary Actions artifacts and caches, and task-owned temporary local materials.

### Completed Baseline State

- [x] WQ-00 — Clean main with 1.1.1 tested with tgrep 1.2.7 and local Homebrew tgrep 1.3.1. Current Claude validator reports ICON_MISSING for both packages.

### Current Work Queue

- [x] WQ-01 — Implement and verify REQ-001 with focused and final checks. `done`
- [ ] WQ-02 — Review, publish and verify REQ-002 through both source tags and catalog sync. `in_progress`
- [ ] WQ-03 — Verify REQ-003 on installed packages, reconcile and clean up. `pending`

### Locked Decisions

- Target workflow 0.12.0, search 1.2.0 and marketplace 1.0.15 after tag checks. Release sources first, then import immutable bundles and update through native clients.
- Preserve privacy preflight and rollback. Validate fresh and mature targets, custom archives, model availability, repeat execution and drift. Keep deterministic work on direct tools.

### Verification

- Validate source and generated packages, current Action SHAs, tests, client manifests and published checksums. Compare installed content, inspect the custom Claude card and reconcile cleanup counts.

### Latest Validation Results

- 2026-12-17 — All 15 tests, package parity and both client validators passed. Homebrew tgrep 1.3.2 passed live searches and upstream shared worktree checks, including restart and isolation.

### Risks And Recovery

- Inspect remote state before retries. Preserve prior releases and protect customized targets. Unavailable client rendering is a reported host limitation. Limit irreversible cleanup to eligible objects after verification.

### Resume Point

- WQ-02 — Publish reviewed candidates after security checks, then verify immutable imports and native updates.

### Plan Fidelity Check

- [x] Outcomes, sources, constraints, decisions and checks are mapped.
- [x] Resume point identifies the first unfinished work.

### Reconciliation Check

- [x] Initial scope matches the observed baseline.
- [ ] Reconcile delivery and cleanup.

### Closure Gate

- [ ] All requirements are terminal and verified.
- [ ] Final release evidence and handoff agree.

### Post-Close Delivery

- Publish the reviewed closure record after release acceptance.

### Handoff Notes

- Continue from the current resume point.

## Recently Completed

- [x] 2026-11-17: Completed tgrep 1.2.7 Guidance And Release 1.1.1. Refreshed shared-worktree freshness, filtering and shutdown guidance. All 12 package tests, the upstream two-worktree qualification with Homebrew tgrep 1.2.7, public-content and secret scans, package validation and exact-head CI passed. [Source PR #10](https://github.com/xeonvs/tgrep-search/pull/10) and [source release](https://github.com/xeonvs/tgrep-search/releases/tag/v1.1.1) delivered. Enabled Codex and Claude Code installations match [catalog 1.0.13](https://github.com/xeonvs/xeonvs-engineering/releases/tag/v1.0.13).
- [x] 2026-10-21: Completed Integrate tgrep 1.2.4 And Release tgrep-search 1.1.0. [Source PR #8](https://github.com/xeonvs/tgrep-search/pull/8), [source release](https://github.com/xeonvs/tgrep-search/releases/tag/v1.1.0), and [catalog 1.0.12](https://github.com/xeonvs/xeonvs-engineering/releases/tag/v1.0.12) verified. Twelve local tests, pinned upstream managed-v2 two-worktree qualification, package/skill/Claude validators, CI and privacy/secret gates passed. Homebrew binary is 1.2.4; Codex/Claude plugins are enabled at 1.1.0 and match released content (Claude-owned .in_use metadata excluded). Shared mode stays opt-in; engineering-workflow remains 0.10.0. Updated setup-python v7.0.0 and CI Python 3.15; other Actions verified current. Canonical checked compact closure completed; existing Claude sessions require reload/restart.
- [x] 2026-09-13: Completed Search Without Mandatory Setup.
- [x] 2026-09-12: Completed tgrep Search 1.0.2 Node 24 Release Actions.
- [x] 2026-09-12: Completed tgrep Search 1.0.2 Plugin Brand Icon.

## Active Work

### tgrep-search 1.0.1 — initial public skill release and publication-workflow correction

- **Status:** completed
- **Release classification:** initial public release
- **Target:** publish an instruction-only, self-contained `tgrep-search` plugin
  for Codex and Claude Code. The same canonical `SKILL.md` remains directly
  installable by OpenCode and other agents that discover standard skill folders.
- **Scope:** platform-neutral canonical skill; generated dual-plugin package;
  public README; deterministic package and privacy validation; Draft review;
  immutable GitHub release; compact release readback. The prior `v1.0.0` tag is retained as an unpublished failed attempt; its workflow could not resolve a pinned third-party action, so it is never retargeted or represented as a release.
- **Non-goals:** bundle a `tgrep` binary; automatically install software; add a
  wrapper, hook, MCP server, telemetry, credentials, user-machine configuration,
  or marketplace catalog content.
- **Security boundary:** package only public instructions and metadata. It must
  contain no local paths, secrets, personal data, indexes, generated caches or
  private repository references.

| ID | State | Work and acceptance evidence |
| --- | --- | --- |
| TS-01 | done | Canonical skill and byte-identical Codex/Claude bundle are present. |
| TS-02 | done | Offline package, manifest and public-content validation passes. |
| TS-03 | done | Exact-head self-review, hosted validation and protected merge completed in PR #1. |
| TS-04 | done | Protected PR #2 corrected the action pin; signed `v1.0.1` published successfully with archive and `SHA256SUMS` readback. `v1.0.0` remains an unpublished failed tag. |

## Completion

**Completed 2026-09-09.** Protected PR #2 corrected the release action pin. The
immutable public GitHub release [`v1.0.1`](https://github.com/xeonvs/tgrep-search/releases/tag/v1.0.1)
was published from commit `e316614144d14efb7bdf63f49ff820a12bdedc84`; its
archive and `SHA256SUMS` were read back. The earlier `v1.0.0` tag remains an
unpublished failed attempt and was neither moved nor reused.

The separate `xeonvs-engineering` catalog may now reference the released package
without changing the skill scope.
