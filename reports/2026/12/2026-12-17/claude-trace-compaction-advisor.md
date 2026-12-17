---
type: capture
review_state: 草稿
pending_revision: false
---

# Claude API 追踪：顾问与上下文压缩的模型调用可分开看

核查时间：2026-12-17T00:03:01.848Z（UTC）

## 问题
排查长程任务时，只看外层模型调用会混淆主模型、顾问和上下文压缩的用量；仅从压缩 span 读 token 的旧面板可能漏值。

## 输入与输出
- 输入：支持 Claude API tracing 的工作区、已配置的 OpenTelemetry 目标和测试请求。顾问需要支持该工具的 Messages API 路径；压缩需实际发生于 Managed Agents 会话，不能只因会话较长便假定发生。
- 输出：带父子关系的 OpenTelemetry spans；顾问和压缩各自的模型及 token 见相应 `anthropic.model_request` 子 span。并不是 Claude Code 的新本地日志开关。

## 流程
1. **开测试目标**：在获授权的测试工作区配置 OTLP/HTTP 目标，先用默认 metadata-only 及无敏感样例；需要关联应用 trace 时传递 W3C traceparent。
2. **选择两条能触发的路径**：在兼容的 Messages 请求中观察工具实际调用顾问；另在 Managed Agents 测试会话等到真实压缩事件，分别读取工具或压缩父节点。
3. **按层级归类而非只看名称**：把 `anthropic.model_request` 按父节点归到外层模型、顾问或压缩，以 trace ID + span ID 去重。旧面板从压缩父节点读 model/token 的查询应改到子节点。
4. **单独核实账务与完成**：不要把父节点累计和已包含的子项重复相加；保留自己记录的任务结束、产物验收及官方用量成本数据。

## 关键机制
12 月 16 日变动是两类子步骤可观察及字段归属变化，不是模型能力提升。外层事件代表操作边界，子 span 表示具体模型调用。可按父子路径归类到固定预算实验，识别时间或 token 增量出现于哪里。

## 作者结果／官方变化
- **顾问增加内层模型调用记录，压缩用量不再从父节点读**：官方 12 月 16 日更新明确顾问模型调用产生 model_request；Managed Agents 的压缩用量和模型字段从该压缩下的模型请求读取。属于接口变化，无作者性能数字。 [依据](https://platform.claude.com/docs/en/release-notes/overview#december-16-2026)
- **父子关系可与 Codex CLI 的本地 JSONL 互补，但不是同一种事件**：Claude 文档定义 API/工具/压缩/模型请求 span 及用量范围；上一期 Codex 条目是本地派工观察，不能把两类事件映射成同一完成信号。 [依据](https://platform.claude.com/docs/en/api/opentelemetry/spans#anthropicmodel_request)

## 局限与未知
- 追踪是尽力投递，可能重复或缺失；采样也会降低覆盖，不能据此对账、证明任务完成或断言没有子调用。
- metadata-only 仍包含标识符等元数据；源文、私有数据、工具输出不要为了测试而开启内容导出。试用工作区需已有权限和兼容产品。

## 工程建议（未实测）
- 对已有面板先做两条无敏感样例：一条没有顾问/压缩的负对照，一条明确含对应事件的正对照。保留未收到 span 的未知结果，再比较 token 归属与端到端时间。

## 原始来源
- [Claude Platform 12 月 16 日更新](https://platform.claude.com/docs/en/release-notes/overview#december-16-2026)
- [逐类 span 字段定义](https://platform.claude.com/docs/en/api/opentelemetry/spans)
- [Claude API OpenTelemetry 说明](https://platform.claude.com/docs/en/manage-claude/opentelemetry)
- [Telemetry 目标与数据模式](https://platform.claude.com/docs/en/api/beta/organization/telemetry_destinations/create)

核查范围：核对官方 2026-12-16 发布说明、span 字段和父子关系、导出数据模式与尽力投递限制。未开通目标或调用 API；未验证生产可用性、费用或速度。
