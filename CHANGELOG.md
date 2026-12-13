# Changelog

[English](CHANGELOG.md) | [中文](CHANGELOG.zh.md)

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-13

### Changed

- Support the DeepSeek Harness 0.3 line: `engines.dsh` and the four seam
  dependency/peer ranges widened from `<0.3.0` to `<0.4.0`. The host gates
  activation on `engines.dsh` alone, so the old ceiling would have silently
  unmounted `subagent_omp` when 0.3.0 went stable. The 0.3.0-rc.1 seam still
  exports `registerProvider`, `ResolvedSubagentStartRequest` and
  `SubagentRun`, so no plugin code change was required; the self-contained
  `vendor/` helpers were re-checked against it (the only seam diff is
  `assertUsableCwd` now throwing `SubagentError` with code `INVALID_CWD`).
- Documentation is now bilingual: README.md is the English main version with
  README.zh.md as its Chinese mirror, and this changelog gains CHANGELOG.zh.md,
  a Chinese page for new entries (earlier releases stay English-only); all four
  files switch language at the top.

## [0.1.2] - 2026-11-13

### Changed

- Compatibility is now declared once as `engines.dsh: ">=0.2.2-rc.1 <0.3.0"`.
  The host gates activation on that field alone (prerelease-aware semver), so a
  DeepSeek Harness `-rc` or patch bump inside the `0.2.x` line no longer
  unmounts the provider and silently removes the `subagent_omp` tool — the
  exact-pin peers used to do precisely that on `0.2.2-rc.3`. `npm test` now
  guards this contract in `test/compat.test.mjs`. The range stops at `0.3.0`,
  where the seam is re-checked by hand.
- Dependency and peer pins moved to `0.2.2-rc.3`, matching the runtime this
  release was verified against. The seam files are byte-identical across
  `0.2.2-rc.1` → `rc.3`, so no code change was required.

### Added

- Offline regression suites under `test/`: provider lifecycle, output
  extraction, cost-cap mapping, the serial-queue ordering contract, and the
  compatibility-range contract (`npm test`).
- GitHub Actions CI: syntax checks, manifest validation, offline suites,
  and `npm pack` integrity on every push and pull request.
- Queue watchdog safety: the serialized run aborts a child that outlives
  `maxTime` plus a 60 s grace, so a hung child cannot block later
  delegations.
- Bounded stdout capture: child JSONL output is capped at 2 MiB (ring
  window keeps the tail) so long runs cannot grow memory without bound.
- Raised the default `maxTime` to `2h`: local engines are unmetered, and
  the previous 30 m default truncated legitimate long tasks. (Both this and
  the two items above shipped in the `0.1.1` code but were never listed in a
  release section.)

### Fixed

- The offline watchdog/cap regression suite is now wired into `npm test` and
  CI; previously it existed in `test/` but no command ran it.
- README reported the `maxTime` default as `30m`; the shipped default is `2h`.

## [0.1.1] - 2026-11-13

### Changed

- Target DeepSeek Harness `0.2.2-rc.2`: `@deepseek-ai/dsh-tool-subagent`
  (dependency) and `@deepseek-ai/dsh-subagent` / `dsh-subprocess` /
  `dsh-timeout` (peers) bumped from `0.2.2-rc.1` to `0.2.2-rc.2`. No code
  changes were required — the vendored out-of-process helpers and the
  `SubagentProvider` seam are byte-identical between the two releases.
- Documentation version references updated to match.

## [0.1.0] - 2026-11-08

### Added

- One-shot OMP subagent provider: each delegation spawns the locally installed
  `omp` CLI with `--print --mode json --no-session`, feeds the task through
  stdin, and returns the answer selected from the child's `agent_end` JSONL
  event.
- Serial run queue: one OMP child at a time in submission order, so a
  single-session local model engine is never oversubscribed.
- Model-facing `subagent_omp` delegation tool, mounted through the shared
  `@deepseek-ai/dsh-tool-subagent` composition.
- Whole-run deadline (`maxTime`, default `30m`) passed to the child as
  `--max-time`; cost-cap exit (code 3) is surfaced as a dedicated diagnostic.
- Self-contained bundle: runtime-only `@deepseek-ai` dependencies ship under
  `vendor/` so a directory-linked install resolves without host node_modules;
  out-of-process seam helpers vendored from `@deepseek-ai/dsh-subagent` (MIT).
- Bilingual display resources (en/zh) and an icon adapted from the
  Oh My Pi project logo.

[0.2.0]: https://github.com/feigo313/dsh-subagent-omp/releases/tag/v0.2.0
[0.1.0]: https://github.com/feigo313/dsh-subagent-omp/releases/tag/v0.1.0
[0.1.1]: https://github.com/feigo313/dsh-subagent-omp/releases/tag/v0.1.1
[0.1.2]: https://github.com/feigo313/dsh-subagent-omp/releases/tag/v0.1.2
