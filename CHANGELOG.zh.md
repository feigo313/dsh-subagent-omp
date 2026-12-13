# 更新日志

[English](CHANGELOG.md) | [中文](CHANGELOG.zh.md)

本文件记录本项目的所有重要变更。格式基于 [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)，本项目遵循 [语义化版本](https://semver.org/spec/v2.0.0.html)。

中文页只翻译新版本条目；`0.1.2` 及更早版本未翻译，完整历史以 [CHANGELOG.md](CHANGELOG.md) 为准。

## [Unreleased]

## [0.2.0] - 2026-12-13

### Changed

- 兼容 DeepSeek Harness 0.3 线：`engines.dsh` 与四个 seam 依赖/peer 范围从 `<0.3.0` 放宽到 `<0.4.0`。宿主只以 `engines.dsh` 作为启用闸门，旧上限会让 `subagent_omp` 在 0.3.0 正式版发布时静默消失。0.3.0-rc.1 的 seam 仍导出 `registerProvider`、`ResolvedSubagentStartRequest` 与 `SubagentRun`，插件代码无需改动；自带的 `vendor/` 辅助文件已对照复核（唯一差异是 `assertUsableCwd` 改抛带 `INVALID_CWD` 错误码的 `SubagentError`）。
- 文档改为双语：README.md 是英文主版，README.zh.md 是它的中文对照版；本更新日志新增 CHANGELOG.zh.md，只翻译新条目，历史版本保持英文；四个文件都在顶部切换语言。

[0.2.0]: https://github.com/feigo313/dsh-subagent-omp/releases/tag/v0.2.0
[0.1.0]: https://github.com/feigo313/dsh-subagent-omp/releases/tag/v0.1.0
[0.1.1]: https://github.com/feigo313/dsh-subagent-omp/releases/tag/v0.1.1
[0.1.2]: https://github.com/feigo313/dsh-subagent-omp/releases/tag/v0.1.2
