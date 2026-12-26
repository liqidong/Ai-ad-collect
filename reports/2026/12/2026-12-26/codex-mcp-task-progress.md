---
type: capture
review_state: 草稿
pending_revision: false
---

# Codex CLI 0.180.0：MCP 长任务从一次调用变成状态跟踪

## 核心问题
工具调用可能很快被服务端接收，但实际渲染、测试或检索还远未完成。同步等待占用调用槽，重试原调用又可能重复启动副作用。新版把可协商的长任务协议纳入 Codex 客户端。

## 输入
Codex CLI 0.180.0（12 月 23 日 GitHub 正式发布），能够通告 Tasks extension 的 MCP 服务、原始 tools/call 和服务端返回的任务 ID/状态。具体连接和服务需要支持 Tasks；不能默认每个旧 MCP 服务都可用。

## 输出
在原工具调用上不断更新的状态与最终结果；App Server 提供带 threadId/turnId/itemId 的 item/mcpToolCall/progress，非交互 JSONL item.updated 带 progress，TUI 对同一行更新。

## 流程
1. **能力协商**：客户端检查对端是否宣告 Tasks 扩展。未协商到的服务仍走原工具协议。不要仅按客户端版本判定服务端支持。
2. **一次提交**：服务端可以返回普通结果，也可以接受任务并返回 ID。返回待处理任务时释放原调用槽，保持接受它的 peer，避免为获取结果再提交原调用。
3. **状态轮询与输入**：按照服务端 poll 间隔或有界退避发 tasks/get；若服务需输入则用 tasks/update。临时轮询错误仅重试读取，受调用剩余期限限制。
4. **关联进度**：初次任务与轮询产生状态，被映射至原 thread/turn/item；重复状态去重，空消息保留上一条有意义状态，慢客户端可合并进度。
5. **完成与取消**：完成结果回到原工具调用，客户端清除进度。中断时即使没有独立 item/completed 也须清空该 turn 的进度。丢弃 pending task 会请求取消，但服务端是否停止外部作业需另核验。

## 机制
控制面采用服务端任务标识，区分接受与执行完成，并把有期限的读取重试与原始动作提交分开。源码的 PendingTask 维持接受调用的连接；TaskCancellation 为 drop 注册取消请求；PollSchedule 尊重服务端 poll hint 并处理 TTL；进度事件按调用 ID 关联。它不是跨进程持久恢复协议，也没有把工具实际外部副作用变成事务。

## 作者报告与证据
- **长任务正式进入 0.180.0**：12 月 23 日正式版发布说明列出 PR #68372 与 #68972；分别在 12 月 16、17 日合入。新增任务状态轮询、输入与进度事件，不是模型升级。 [来源](https://github.com/openai/codex/releases/tag/rust-v0.180.0)
- **重试不重复原调用的测试范围**：#68372 作者列出的集成用例包括多次请求输入、并行调用、取消、超时及轮询重试；关注 tests 不重新发 tools/call。无 GPU 或真实服务端吞吐数据。 [来源](https://github.com/openai/codex/pull/68372)
- **进度事件不混入其他工具**：#68972 作者描述去重、慢消费者合并、交叉调用与线程切换，测试 CLI 文本和 JSONL；App Server 文档说明原调用匹配及终止清理。 [来源](https://github.com/openai/codex/pull/68972)

## 局限与未验证
- 需要对端协商 Tasks 扩展；没有在任意第三方 MCP、HTTP 或订阅环境上实测。host-owned codex_apps HTTP 默认 Legacy，另有 opt-in 特征开关；不要把它误套到第三方服务。
- 轮询失败不会重新启动原任务，但初次提交响应丢失的去重、服务自身重启、GPU 作业与产物持久化仍由服务实现。
- 取消是请求而非已确认回滚；进度文本或 item/completed 不证明成果符合验收。作者测试无真实生产平均延迟/成本比较。

## 工程建议
- 先在隔离目录用一个返回任务 ID 的只读假服务示范：等待 3 次轮询，故意让其中一次暂时失败，记录原 tools/call 次数须为 1；同时发另一个无副作用调用确认不占原槽。测试等待输入、取消、错误与超时。
- 非交互日志把 progress 当非终态，按 thread/turn/item ID 关联。Runner 自行记录 job_id、输入 hash、完成产物 hash、失败/取消结果；必要时查询实际后端状态，勿把工具状态文本当成果。
- 在各机器记录实际 CLI 版本和服务协商结果后再接长时间算法训练；先不改现有运行器。

## 阅读范围
已读发布日期、两项合并 PR、固定版本 tool_task.rs 的能力检查/轮询/取消及进度分支和 App Server 文档相关段落；没有安装或实跑 Codex、MCP 服务或 GPU 作业。

核查时间：2026-12-26T00:03:05.301Z

## 原始来源
- [Codex 0.180.0 发布](https://github.com/openai/codex/releases/tag/rust-v0.180.0)
- [PR #68372 MCP Tasks](https://github.com/openai/codex/pull/68372)
- [PR #68972 进度与 JSONL](https://github.com/openai/codex/pull/68972)
- [0.180.0 固定版任务实现](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/rmcp-client/src/tool_task.rs)
- [0.180.0 App Server 文档](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/app-server/README.md)
