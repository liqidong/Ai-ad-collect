---
type: capture
review_state: 草稿
pending_revision: false
---

# Claude Code 2.1.337：执行中的 Skill 可切到后台

## 问题

运行耗时的检查时，用户常要继续问下一题。但依赖检查结果的工作必须等待，后台执行也不应被误认为独立环境、权限隔离或强制验收。

## 输入与输出

已获准使用的 Claude Code Desktop、cloud 或 Remote Control 会话，以及正在运行的 Skill。发布说明排除第三方提供商。对已有的声明式 `context: fork` 路径，输入还包括自包含的 SKILL.md、需要的参数和明确的访问范围。

新版本提供运行中的 Skill 的后台操作入口；官方文档另外描述 fork Skill 的子 Agent 结果回送和等待行为。不输出 GPU 资源，也不对结果正确、可复现或写操作回滚作保证。

## 流程

### 1. 选择可并行的操作

用已审核的只读仓库扫描或结果清点做对照，不从发布或写模型权重的任务试起。记录客户端版本、运行位置、会话类型和触发的 Skill。

### 2. 比较前台和运行中转后台

同一个受支持客户端分别运行同一 Skill。后台一轮在 Skill 运行时观察是否提供 Run in background，转入后提出一条无关的只读问题，记录首次响应和 Skill 结果是否回到原会话。

### 3. 单测依赖结果的门禁

对已有 `context: fork` 路径，单独用 `background: false` 检查发起当前轮是否等回结果。用明确的 PASS/FAIL 产物判定后续是否可以启动，不把等待行为当作自动阻断。

## 机制

本次新增的是受支持表面上的运行中操作，不是首次引入 Skill 或子 Agent。`context: fork` 是另一条声明式机制：从 Skill 内容启动隔离上下文的子 Agent，不自动继承当前对话；该机制的后台分支有更窄工具集。Remote Control 控制的进程仍在原机器运行；云端会话则用云基础设施。

## 官方证据

- **官方版本增量：运行中可切换。** v2.1.337（12 月 4 日 UTC）新增 Desktop、cloud 和 Remote Control 的 Skill 后台入口，排除第三方供应商；发布说明提到 `background: false` 可使其留在当前对话。没有厂商吞吐或任务成功率数据。 [原文](https://github.com/anthropics/claude-code/releases/tag/v2.1.337)
- **已有声明式语义：不是所有入口都异步。** Skill 文档将 `background` 字段定义在 `context: fork` 下；`-p`、Agent SDK、禁用后台、同一 Skill 仍运行、以及特定计划任务等场景会等待。不把这一字段推广到所有非 fork Skill。 [原文](https://code.claude.com/docs/en/skills#run-skills-in-a-subagent)
- **后台写入不保证被 `/rewind` 撤销。** 官方文档说明后台 fork Skill 写入不纳入主会话的检查点，因此测试先只读；如果需要写文件，事先准备独立工作区与明确的版本恢复点。 [原文](https://code.claude.com/docs/en/skills#run-skills-in-a-subagent)

## 局限

- 未安装或实测 2.1.337，也未验证特定账号是否出现按钮。实际可用以客户端、账号、管理策略和承载方式为准。
- 后台运行不代表能脱离宿主、拥有任意工具、自动恢复或令每个有副作用的动作只执行一次。
- 没有证据证明更快生成、更少 token 或更高的代码质量；应分别记录响应、不丢结果、工作副作用。

## 工程建议（未实测）

- 可把独立日志汇总或第二视角审阅移到后台；发布、改检查点或视觉验收这些有依赖的步骤仍等待显式结果。
- 最小验收：记录应有 1 次产物返回、并行请求的响应证据和 `git status --porcelain` 不变化。没看到按钮先核版本及提供商，不用更宽权限弥补。

## 核查范围与来源

核读 v2.1.337 发布说明、官方 Skill `context: fork` 和 Remote Control 文档；未运行新客户端，不做性能推断。

- [Anthropic 官方 v2.1.337 发布说明](https://github.com/anthropics/claude-code/releases/tag/v2.1.337)
- [Claude Code Skill 文档](https://code.claude.com/docs/en/skills#run-skills-in-a-subagent)
- [Remote Control 的运行位置与前提](https://code.claude.com/docs/en/remote-control)
