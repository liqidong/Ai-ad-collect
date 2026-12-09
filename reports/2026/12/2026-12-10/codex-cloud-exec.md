---
type: capture
review_state: 草稿
pending_revision: false
date: 2026-12-10
---

# Codex CLI 0.175.0：云端审查可脚本化，但恢复不会重选模型

核读 0.175.0 官方发布说明、#65586、#65173 及固定标签中与 Cloud 校验、线程创建/续跑、完成状态有关的源码。无用户账号、客户端或 CI 实跑。

## 问题

此前 0.174.0 已能从终端打开或恢复交互式 Cloud 会话。0.175.0 的变化是脚本能提交独立 Cloud 工作、接收事件并检查结果。关键边界是不要把命令可脚本化，误解成恢复同一会话时可重选模型、指定推理强度，或把事件流当成已验收的报告。

## 输入与输出

- 输入：CLI 0.175.0、已保存的 ChatGPT 登录凭据、有权使用的 Cloud 环境和任务提示。新任务可明确指定保存的环境；从已配置的 GitHub 检出启动时，CLI 也可尝试推断。继续任务需明确的 Cloud 线程 UUID，而不是任意本地线程 ID。
- 输出：非交互运行的可读输出或 JSONL 事件。可取得线程和消息标识，并检查终态及最终报告。JSONL 约束的是事件封装，不约束模型正文的 JSON 结构，不代表审查结论正确、已经通过审批或只计费一次。

## 步骤

1. **选择环境并提交：** 新线程用 `codex exec --cloud --cloud-env <saved-env> --json "只读审查指定公开文件，列出检查命令和证据"`。先检查环境、仓库和目标分支是预期的。以已登录身份调用 Cloud，创建线程时传模型选择；不把本地工作树当成已上传。
2. **跟踪活动与终态：** 将 JSONL 流与线程标识、消息标识、退出状态一并留存；读到一条文字不意味着任务成功。如果明确报告等待审批或用户输入，转交交互客户端处理，不在脚本里绕过。
3. **继续或恢复：** 用 Cloud UUID 找回原任务。Cloud 恢复提交新一轮时不传模型覆盖，Cloud 调用也没有传入推理强度覆盖；与自托管 `exec --remote` 的转发路径不同。提交结果不明时先核对原线程和消息，不直接再提交。
4. **独立验证结果：** 校验输出包含约定的报告、检查命令和可复核证据，核对仓库、文件和运行轮次。无报告、有旧报告、或者检查命令不可复核都不通过。

## 机制

标签源码把 Cloud 环境选择、线程创建、回合提交和事件输出分开。Cloud 在新建线程时用模型参数；在 Cloud turn-start 请求中不发送模型覆盖，调用也不传 effort。`--output-schema` 在 Cloud 参数验证阶段不受支持；可另用本地校验来约束结果。旧 `codex cloud` 和 `codex apply` 被移除，不能把自动应用 diff 的脚本仅靠改名迁移。

## 公开证据

- **稳定版确实发布了非交互入口。** 0.175.0 发布记录为 12 月 9 日 01:53 UTC；#65586 给出凭据、环境、UUID 恢复、JSONL 和等待用户时的错误处理。0.174.0 的交互 Cloud 不等于这些脚本语义。 [原始来源](https://github.com/openai/codex/pull/65586)
- **不能视为精确模型与 effort 的调度接口。** 标签源码 `run_cloud` 将 effort 留空；Cloud turn-start 的 model 留空，模型仅作为新线程创建参数。Cloud 模式拒绝 `--output-schema`、`exec fork` 和 `exec review`。这些是源码结论，不是账户实测。 [原始来源](https://github.com/openai/codex/blob/rust-v0.175.0/codex-rs/exec/src/remote.rs#L88-L147)
- **迁移是行为变化，不只命令更名。** #65173 删除旧 `codex cloud` / `codex apply`。新入口提供远程任务提交和读取结果，不应假定它保留旧命令的本地应用 diff 行为。 [原始来源](https://github.com/openai/codex/pull/65173)

## 限制与未知

- 没有在具体账号、操作系统或 CI 环境执行，无法确认登录资格、实际服务模型、限额、扣量及网络时延。
- 没有公开量化证据证明这一入口本身提高审查准确率或编码质量。
- Cloud 的终态与模型报告验收是两件事；等待审批、已有活动回合或结果不明确时不应盲目重试。
- 如需每个 worker 明确选择模型与 effort，应检查当前客户端实际提供的原生子代理能力；不要仅凭新版本或模型自报判断运行参数。

## 工程建议（未实跑）

- 最小试验：在可丢弃环境执行一次无写入审查，预期输出一个小报告。分别验证正确回执、旧报告拒收及网络结果不明先查已有任务，勿用生产仓库试重试。
- 把 `submitted / needs_input / completed / report_validated` 分别记录；产物另验仓库提交、任务 ID、回合 ID 与内容。使用本地结构校验，不依靠 JSONL 自动保证模型正文合规。
- 有 `codex apply` 依赖时先盘点旧脚本是否修改本地工作树，再安排独立的人审或已有补丁流程；不要直接切默认入口。

## 原始来源

- [Codex CLI 0.175.0 官方发布说明](https://github.com/openai/codex/releases/tag/rust-v0.175.0)
- [新增非交互 Cloud exec（PR #65586）](https://github.com/openai/codex/pull/65586)
- [固定版本：Cloud/Remote 参数校验和提交实现](https://github.com/openai/codex/blob/rust-v0.175.0/codex-rs/exec/src/remote.rs)
- [固定版本：执行完成与审批状态处理](https://github.com/openai/codex/blob/rust-v0.175.0/codex-rs/exec/src/lib.rs#L1560-L1634)
- [移除旧命令（PR #65173）](https://github.com/openai/codex/pull/65173)
