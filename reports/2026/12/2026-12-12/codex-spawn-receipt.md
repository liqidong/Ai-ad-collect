---
type: capture
review_state: 草稿
pending_revision: false
---

# Codex CLI 0.176.0：子代理创建有日志，但不代表工作完成

核查时间：2026-12-12T00:05:32.016Z

## 阅读与证据范围

已查 0.176.0 官方版本说明、标签事件处理源码和两条原始 PR；没有执行本地或 Cloud CLI。

## 问题

父任务通过 CLI 使用子代理时，过去主要从文本判断是否创建子任务；新增结构化日志后容易把创建工具的 completed 误读成工作完成。

## 输入与输出

- 输入：本地使用官方 0.176.0 CLI 的 codex exec --json，且当前配置/账户允许原生子代理；需要父任务、候选工作代理和一个确定的验收测试。
- 输出：本地 JSONL 的子代理创建收据（含父、子线程 ID）和部分 agent_message 的 phase；不包含真实使用的模型或推理档位，也不是验收结果。

## 流程

### 1. 保留任务和路由请求

在新子任务发起前记录简短任务说明、请求模型及档位，保存原始日志，不从创建事件猜这些字段。

### 2. 识别创建收据

匹配 collab_tool_call 的 spawn_agent 及 receiver_thread_ids；V2 识别到已创建的子线程时成对产出 started/completed，同一子线程去重。

### 3. 独立验收产物

等相关工作终止后，读取确切结果及 diff，在相同版本复跑约定测试。不要让 phase、父进程零退出或存在子线程自动推进为验收完成。

## 关键机制

与 0.175.0 的 Cloud 非交互命令不同，这是 0.176.0 本地 JSONL 的可观测性增加。创建是工具调用完成而非子工作完成，补记机制也使事件出现时刻不等于子线程精确启动时刻。

## 来源事实与实验

- **12 月 10 日正式版增加阶段字段和子代理创建事件。** 官方版本说明列 PR #65606 和 #66223；V2 标签源码中该事件含 sender_thread_id 与 receiver_thread_ids，prompt 为空且 agents_states 为空，并立即发同 ID 的开始/结束对。非运行性能结果。 [原始依据](https://github.com/openai/codex/releases/tag/rust-v0.176.0)
- **phase 可以帮助界面区分消息，但不是独立回执。** PR #65606 增加可选消息 phase；PR #66223 测试创建记录，未据此认证模型与实际验证。 [原始依据](https://github.com/openai/codex/pull/65606)

## 局限与未知

- 仅核对官方发布与标签源码；未安装、实跑或核实账户可用模型。不能类推到 Cloud、早期版本或未启用子代理的环境。

## 工程建议（未实测）

- 在临时工程给子代理一条带固定测试的小修改；记录 child ID，先验证只看到 spawn 完成时不关闭任务，再对精确 diff 和测试结果做独立验收。
- 把 requested_model 和 independently_observed_model 分开。无可独立核对的观察字段就记未知，不用相似措辞、模型自报或账单猜。

## 原始来源

- [官方 0.176.0 发布说明](https://github.com/openai/codex/releases/tag/rust-v0.176.0)
- [标签源码：本地产生 JSONL 事件](https://github.com/openai/codex/blob/rust-v0.176.0/codex-rs/exec/src/event_processor_with_jsonl_output.rs)
- [创建事件实现及测试](https://github.com/openai/codex/pull/66223)
- [消息 phase 改动](https://github.com/openai/codex/pull/65606)
