# Execution Plans

plan_schema_version: 2

Use this file for active, blocked, ready-for-closure, or recently completed
execution work. Preserve the repository's completed release record below.

## Active Plan: Integrate tgrep 1.3.4 in tgrep-search 1.3.0 and update the release action

Status: active
Owner: root
Last Updated: 2026-12-29

### Goal

Integrate tgrep 1.3.4 in tgrep-search 1.3.0 and update the release action.

### Plan Origin

direct_execution

### Requested Scope

Update audited dependencies and Actions and adopt [tgrep 1.3.4](https://github.com/microsoft/tgrep/releases/tag/v1.3.4) locally across the three engineering repositories.

### Requirement Traceability

| Requirement | Complete outcome | Source | Work queue | Acceptance or validation | Status |
| --- | --- | --- | --- | --- | --- |
| REQ-001 | Integrate tgrep 1.3.4 in tgrep-search 1.3.0 and update the release action | user | WQ-01 | Live CLI and server regressions, package parity and public validation | done |
| REQ-002 | Update maintainer guidance, publish and verify local adoption | user | WQ-02 | Review diff, installed versions and authorization | in_progress |

### Explicit Non-Goals

No Toolkit changes or unrelated target migrations.

### Constraints

Preserve existing research and history. Use native installations and released bytes for the catalog. No cache edits.

### Inputs And Sources

User follow-up and [release action](https://github.com/softprops/action-gh-release/releases/tag/v3.1.1).

### User Decisions And Answers

Leave Toolkit to its release session. User authorized selective planning, coordinated releases and local updates.

### Completed Baseline State

- [x] WQ-00 — Reviewed dependency inventory, observed local tgrep 1.3.4 after Homebrew upgrade.

### Current Work Queue

- [x] WQ-01 — REQ-001. Implement and validate the scoped updates. `done`
- [ ] WQ-02 — REQ-002. Update instructions, review, publish and verify local adoption. `in_progress`

### Locked Decisions

Keep installation separate from publishing. Apply G+ with refined requirement and acceptance tracking to maintainer instructions.

### Verification

Live CLI and server regressions, package parity and public validation. Check affected versions and review all changes.

### Latest Validation Results

- 2026-12-29 — 19 tests passed on 1.3.4, canonical parity, public package, Claude validation, credential rotation and tree scan passed.

### Risks And Recovery

Keep prior releases available. If validation fails, repair locally before delivery.

### Resume Point

- WQ-02 — Prepare authorized release with workflow 0.13.0, tgrep-search 1.3.0 and marketplace 1.0.17. Both clients are enabled on 1.2.0. Import only released bytes before native updates.

### Plan Fidelity Check

- [x] All outcomes, sources, decisions, checks and constraints mapped.

### Reconciliation Check

- [ ] Check final state against the request.

### Closure Gate

- [ ] Review and verify results.

### Post-Close Delivery

- Publication and installation required before closure.

### Handoff Notes

- Preserve unrelated work.

## Recently Completed

- [x] 2026-12-29: Verified that the standalone public validator rejects missing or byte-different shared-worktree references. All 16 local tests passed.
- [x] 2026-12-17: Completed Tgrep Search 1.2.0. [PR #12](https://github.com/xeonvs/tgrep-search/pull/12) shipped tgrep 1.3.2 guidance and the Claude directory icon. All 15 tests, live search and shared worktree checks, CI, security and release checksum passed. Marketplace 1.0.15 delivered identical enabled copies to Codex and Claude Code. GitHub accepted log cleanup for 26 older runs.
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
