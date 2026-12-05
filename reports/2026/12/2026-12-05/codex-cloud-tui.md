---
type: capture
review_state: 草稿
pending_revision: false
date: 2026-12-05
verified_at: 2026-12-05T00:03:27.964Z
---

# Codex 0.174.0：从终端交互式打开 Cloud 会话

## 问题
终端入口与执行地点需要分开。看见任务在终端出现，不代表工具在本地工作目录、显卡或数据盘上运行。需要可恢复的 Cloud 会话、可核验的环境选择，以及分别记录本地与云侧结果。

## 输入与输出
- 输入：Codex CLI 0.174.0、具有 Cloud 权限的账号和可用环境。创建时可显式加 --env <ENV_ID>；恢复时用 codex resume --cloud 选择已有会话。
- 输出：交互式 Cloud 聊天及可后续重新打开的会话；Agent Command Center 可一起查看本地与连接的云端任务。

## 流程
1. **选择环境**：先确认目标是云端还是本地；用无敏感数据的测试项目核对可用 Cloud 环境。
2. **开始交互**：用 codex --cloud 进入云聊天，需要指定目标时传 --env。按项目记住的选择是便利功能，不替代本次环境核对。
3. **重新打开**：通过 codex resume --cloud 返回已有会话；检查正确项目、可读工作目录和无副作用标记。
4. **复验子任务（单独）**：如还要验证多代理，分别看新派发、热追问与确认冷恢复后的子任务。模型与强度以该子任务 turn ID 的客户端记录为证，不看自报。

## 机制
新版新增从终端直接创建或重开交互式 Cloud Chat 的 CLI 入口及按项目记忆环境。V2 子任务冷恢复是另一条机制：有保存 model 时在应用角色后再恢复保存的 model/provider，而 effort 在应用角色前设置；有显式角色 effort 时可被覆盖。0.173.0 已有这段顺序，不把它当 0.174.0 的新增功能。

## 来源事实与结果
- **正式版新增交互式 Cloud 启动和恢复**：发布说明明确列出 codex --cloud、codex resume --cloud 和新建时 --env；不等于旧版本没有其他云任务入口。 [原始依据](https://github.com/openai/codex/releases/tag/rust-v0.174.0)
- **按项目记忆环境；任务区可并排查看**：PR #65033 对应项目级环境记忆。终端任务区的停靠、调整宽度还需 features.tui_workspace 及合适终端尺寸。 [原始依据](https://github.com/openai/codex/pull/65033)
- **V2 冷恢复的模型与强度次序不对称**：固定版本源码：旧 model 存在时覆盖角色模型；旧 provider 若在当前配置不可解析会报错。只改角色不等于旧任务已换模型。 [原始依据](https://github.com/openai/codex/blob/rust-v0.174.0/codex-rs/core/src/agent/control/spawn.rs#L292-L405)

## 限制与未知
- 正式发布的功能不等于所有账号、客户端和环境均可用。未亲自在客户端运行或查账号资格。
- Cloud 入口不自动获得本地 GPU、挂载盘或未提交文件。客户端持久化 model/effort 不代表服务端实际模型或成本。
- 多代理恢复结论仅限源码中的 V2 冷路径；已加载的子线程可能直接复用当前运行时。

## 工程建议（未复现）
- 在无私有数据的测试项目只读检查版本与工作目录，新建一条有短标记的 Cloud 会话，重开后验证标记和环境一致；不先把长训任务交过去。
- 云端适合先检查项目结构与复现说明，依赖本地数据或特定 GPU 的实验须先核验对应环境。
- 需要为旧任务换模型时优先建新子任务，并传最小可执行交接，避免误以为改角色配置可迁移已保存会话。

## 阅读范围
核对正式发布页、相关 PR 及 0.173.0/0.174.0 版本源码；未安装或在客户端、API 或私有项目中运行。

## 原始来源
- [0.174.0 正式发布](https://github.com/openai/codex/releases/tag/rust-v0.174.0)
- [交互式 Cloud 入口 PR](https://github.com/openai/codex/pull/65063)
- [环境记忆 PR](https://github.com/openai/codex/pull/65033)
- [0.174.0 V2 冷恢复](https://github.com/openai/codex/blob/rust-v0.174.0/codex-rs/core/src/agent/control/spawn.rs#L292-L405)
- [0.173.0 对照源码](https://github.com/openai/codex/blob/rust-v0.173.0/codex-rs/core/src/agent/control/spawn.rs#L288-L398)
