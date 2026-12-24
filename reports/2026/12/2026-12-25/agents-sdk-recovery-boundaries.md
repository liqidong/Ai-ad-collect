---
type: capture
review_state: 草稿
pending_revision: false
---

# OpenAI Agents SDK 0.30.0：工具已经执行，恢复时如何避免再做一次？

核查日期：2026-12-25（北京时间）

## 核心问题
长任务的工具动作、模型输出、审批和会话持久化在不同阶段完成。若工具已产生副作用，但历史写入失败或网络在返回前超时，直接重试可能重复执行；把所有错误都视为可以重试同样危险。12 月 24 日发布的稳定 v0.30.0 中，三项恢复边界修复分别覆盖客户端 Session、服务端历史与 hosted MCP WebSocket。

## 输入
已有 Agent run 或恢复状态；原始 Session（客户端持久化路径）或服务端会话；已完成工具的结果与 call ID；同一模型响应中待处理审批；延迟到下一步的新输入；WebSocket 故障或保存失败。不同的修复针对不同执行路径，不意味着同时启用三种模式。

## 输出
在可确认原 Session 历史时，恢复原审批 ID 和已提交工具结果；服务端历史恢复时按既定顺序发送缺失的结果及输入；对无法确认 hosted MCP 已执行与否的超时标记为 replay-unsafe，默认阻止重放。

## 流程
- **1. 留存动作边界**：把调用、执行结果、审批 ID、持久化确认分开。PR #6976 处理已执行工具与新审批来自同一响应、恢复中的客户端 Session 写入失败的情况。
- **2. 恢复前核对会话**：用同一个 Session 和没有歧义的历史核对挂起的写入；如果存储已提交但确认丢失也先对账，而不是重新调用工具。首次保存尚未完成的审批状态需要 schema 1.29 读取器。
- **3. 处理延迟输入**：PR #6982 针对 server-managed history：工具结束 hook 失败，检查点保留已提交结果；恢复后只提交工具结果、原延迟输入、后来暂存输入，依次发送；已开始但尚未提交输出的工具不能自动重跑。
- **4. 判断网络重试**：PR #6973 将无 conversation/previous response ID 的 hosted MCP WebSocket 在首个响应事件前发生的收发超时归为不安全重放；默认仍阻止重放，只在应用明确接受风险且其他安全约束允许时才可能重试。
- **5. 验收结果与审批**：检查恢复前后执行计数、call ID、审批状态、历史副本及最终结果。外部作业还要检查实际进程和输出文件，不能用一条成功日志代替。

## 机制
增量不是新 Agent 模型，而是执行与持久状态之间的恢复协议。已提交的工具结果是一种事实；网络响应缺失不是未执行的证明。把已知提交与未知执行分别处理，能避免盲目重发并保留人审决策。应用层仍需用任务 ID、外部作业记录和幂等键实现跨服务的重复动作控制。

## 作者报告与证据
- **客户端 Session 恢复覆盖保存前失败、提交后确认丢失、JSON 恢复及流式失败**：PR #6976 作者报告定位 4 类故障，聚焦测试 2,067 项通过；全量 16,660 通过、160 跳过、19 警告；排除原生 macOS sandbox 测试。（[来源](https://github.com/openai/openai-agents-python/pull/6976)）
- **服务端延期输入恢复保持顺序和单份历史**：PR #6982 作者报告 115 项聚焦恢复和会话测试、10 项 guardrail 测试通过；全量重跑 16,652 通过、187 跳过。首轮有无关 tracing 顺序断言失败，隔离和重跑通过；无真实 API 请求。（[来源](https://github.com/openai/openai-agents-python/pull/6982)）
- **WebSocket 超时不再被混同为安全重试**：PR #6973 通过 Mock WebSocket 对比是否明确接受重放风险时的发送次数与审批输入；1,272 项模型测试通过、1 项跳过，全量 16,257 通过、160 跳过。（[来源](https://github.com/openai/openai-agents-python/pull/6973)）

## 局限与未知
- 这三项是特定路径的 SDK 修复，不是任意外部系统的 exactly-once 执行保证。
- 测试数量来自作者 PR，不能外推成真实工作负载可靠率、GPU 作业恢复或跨机器迁移。
- 不能把 v1.0 alpha 的 Codex adapter 功能混入稳定 v0.30.0；实际应用需核对使用的 SDK 版本及会话模式。

## 工程建议
- 最小测试：虚构一个仅递增本地计数器的工具，模拟在持久化提交前/后失败，验证工具实际执行次数为 1，待审批 call ID 不变。
- 再用无外部副作用的模拟 MCP 检查首事件前超时是否被阻塞；不因默认拒绝而打开真实副作用重放。
- 实际训练、渲染、数据导出任务的启动、产物提交与 Agent 回复分别记录；未知时先按 job ID 查询而非重启任务。

## 阅读范围
核查了稳定版本发布说明及三项已合并 PR 的故障机制、变更范围和测试计划；未运行 SDK、读取用户代码或复现实验。

## 来源
- [OpenAI Agents SDK v0.30.0](https://github.com/openai/openai-agents-python/releases/tag/v0.30.0)
- [PR #6976：Session 写入失败后的审批恢复](https://github.com/openai/openai-agents-python/pull/6976)
- [PR #6982：deferred input 与 tool end hook](https://github.com/openai/openai-agents-python/pull/6982)
- [PR #6973：WebSocket 重放风险](https://github.com/openai/openai-agents-python/pull/6973)
