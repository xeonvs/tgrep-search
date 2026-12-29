# Execution Plans

plan_schema_version: 2

Use this file for active, blocked, ready-for-closure, or recently completed
execution work. Preserve the repository's completed release record below.

## Recently Completed

- [x] 2026-12-29: Released [tgrep-search 1.3.0](https://github.com/xeonvs/tgrep-search/releases/tag/v1.3.0) with authenticated server and search guidance. All 19 tests passed with tgrep 1.3.4. Verified enabled installations and matching plugin bytes in Codex and Claude Code.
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
