# dsh-subagent-omp

[English](README.md) | [中文](README.zh.md)

DeepSeek Harness 插件：一次一个任务，把活委派给本机已安装的
[OMP (oh-my-pi)](https://github.com/can1357/oh-my-pi) 代理。派出去的
`omp` 子进程按**它自己的 `~/.omp` 配置**运行——供应商、模型绑定、MCP
服务器、审批设置，都是你的 OMP 安装里本来那套。本插件从不配置、也不
覆盖它们。

插件图标改编自 Oh My Pi 项目 logo（`assets/icon.svg`，MIT，
© Mario Zechner, Can Bölük, Stencil Labs, Inc.）。

变更记录见 [CHANGELOG.zh.md](CHANGELOG.zh.md)。

## 它做什么

- 在 DSH 的 agent-team 接缝里注册一个一次性子代理供应商（`omp`）。
- 与内置的 `subagent` / `subagent_fork` 并列，暴露一个面向模型的工具
  `subagent_omp`。OMP bundle 启用后，模型可以把一个自包含的任务交给本机
  OMP 安装，并拿回最终答案。
- 每次委派都拉起 `omp --print --mode json --no-session`，任务经 stdin
  送入，最终答案取自 JSONL 的 `agent_end` 事件。
- **串行**委派：同一时刻只有一个 OMP 子进程，按提交顺序执行。这是单会话
  本地模型引擎的必需条件（llama.cpp 风格的服务器一次只服务一个请求）；
  对云端 OMP 配置则没有坏处。
- 一次性语义，与官方 `@deepseek-ai/dsh-subagent-codex` 和
  `@deepseek-ai/dsh-subagent-claude-code` 两个 bundle 一致：子进程收不到
  后续消息，运行结束后磁盘上也不留 OMP 会话。

## 什么时候用

当被委派的任务应当在父会话（Session）的工作目录里，以一个全新的、无人
值守的 OMP 会话运行时，装这个 Profile Bundle——通常是为了消耗本地模型
（或另一种计费方式）的额度，而不是走 harness 自己的 LLM 路由。每次委派只用一个
自包含的文本任务，只返回选中的答案或一条安全的失败诊断。原生 OMP 配置与
认证始终权威。当「跑在 OMP 运行时自己的模型上」比「能继续对话」或
「能带 harness 侧工具」更重要时，选它。

这几个同级委派工具之间怎么路由，由模型在调用时决定；工具描述里的
「一次性」措辞与官方产品供应商一致，所以当用户点名 OMP，或模型判断某项
工作适合卸载到 OMP 运行时，委派就落到 OMP 上。没有自动兜底：`subagent`
（进程内）、`subagent_fork`（继承上下文）和 `subagent_omp` 三者并存，
谁也不接管别人的任务。

## 已知限制与暂缓事项

这些限制界定了这个供应商在什么情况下不合适、或需要特别的运维照看。它们是
当前这个包的约束，不是对 OMP 的全面比较，也不是待办清单。

- **每次运行一个全新进程、一个回合** —— 没有继续、恢复、池化、进度流，
  也没有 OMP 会话持久化（`--no-session`）。
- **静态实例选择** —— Profile 行固定了供应商名称与工具绑定；调用不能动态
  选择或更换模型（子进程继承 `~/.omp` 绑定的那套）。
- **认证与配置保持原生** —— Bundle 只拉起 CLI，不创建账号、不登录、不改写
  OMP 设置；缺少 API key 或供应商不可达，会表现为子进程运行失败，诊断是
  子进程 stderr 的尾部。
- **委派时必须能找到 `omp` 可执行文件** —— 解析优先取 npm 包的 bin 入口，
  取不到则回退到宿主 PATH 上的 `omp`；包里不附带 OMP 负载。
- **运行是串行的** —— 第二次委派会排队，直到前一个子进程的运行结束；经这个
  供应商做并行扇出不可能。
- **没有人工审批通道** —— 子进程按用户 OMP 配置授予的审批模式运行；本 Bundle
  不增加任何交互通道。
- **助手消息体只有选中的答案文本** —— 推理、中间消息、工具流量和用量都留在
  父会话之外；运行失败则给出安全诊断。
- **没有可选的共享能力** —— `agentPreset`、`agentOptions`、输出 schema
  和 harness 深度限制，都会被共享服务针对这个供应商拒绝。
- **除 `maxTime` 外没有墙钟超时** —— 子进程在配置的截止时间被终止，此前
  改动过的文件或外部系统不会恢复。

## 安装

### 方式一：插件市场（Discover 标签页）

一旦在 [awesome-dsh-plugin](https://awesome-dsh-plugin.com/) 上架，就可以
在 Harness 插件市场（Plugins → Discover）里搜索 `dsh-subagent-omp` 并
安装。

### 方式二：npm

```bash
npm install -g dsh-subagent-omp
```

然后把 Harness 指向这个包目录，或用 `plugin_manager` 工具安装：

```
plugin_manager install_bundle --target <global-node_modules>/dsh-subagent-omp
```

新的 npm 发布受 harness profile 的新鲜发布策略（`minimumReleaseAge`）
约束；刚发布的版本大约要等一个小时才可安装。

### 方式三：GitHub Release

从 [Releases 页面](https://github.com/feigo313/dsh-subagent-omp/releases)
下载预构建的 tarball，用 `plugin_manager` 的 `install_bundle` 指向该
`.tgz` 文件安装；或者在 profile 的 `package.json` 里把依赖钉成本地
`file:` 路径（`file:` 条目会带上锁文件完整性，URL 条目不会）。

### 开发：本地检出

在 Harness 插件管理器里选「Install from directory」并选中这个检出；或用
`plugin_manager`，`action: install_bundle`，路径给这个目录的绝对路径。

## 配置

bundle 暴露一个设置项（`subagent-omp`）：

| 键 | 默认值 | 含义 |
| --- | --- | --- |
| `providerName` | `omp` | 供应商的注册名。 |
| `maxTime` | `2h` | 整次运行的截止时间，以 `--max-time` 传给子进程（`<number>[s\|m\|h]`）。 |
| `env` | `{}` | 合并到已清洗的父环境之上的额外环境变量。 |
| `disposeGraceMs` | `3000` | 受管子进程的终止宽限期。 |

## 环境要求

- 一个能从宿主解析到的 `omp` 可执行文件（PATH 或 npm 包）。
- DeepSeek Harness `>=0.2.2-rc.1 <0.3.0` —— 只通过 `engines.dsh` 声明
  一次，宿主正是以这个字段作为插件启用的闸门，所以该范围内的一次 DSH
  release-candidate 或补丁版本升级，不需要重新发布插件（subagent 接缝由
  宿主提供；只在运行期用的依赖随本 bundle 的 `vendor/` 树一起发布，因此
  目录链接安装到哪都能解析）。

## 许可

MIT —— 见 [LICENSE](LICENSE)。本 bundle 里的第三方代码与资产各带归属：
`vendor/out-of-process.js` 含有来自 `@deepseek-ai/dsh-subagent` 的 MIT
许可代码，`icon.svg` 改编自 MIT 许可的 Oh My Pi 项目 logo
（`assets/icon.svg`）。
