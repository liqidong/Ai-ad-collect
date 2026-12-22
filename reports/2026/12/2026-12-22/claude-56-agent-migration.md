---
type: capture
review_state: 草稿
pending_revision: false
---

# Claude 5.6 已开放：Agent 升级不能只换 model ID

核查时间：2026-12-22T00:06:20.292Z

## 问题与输入输出
旧 Agent 常关闭 thinking、把 max_tokens 当作纯文本上限，或依赖强制工具调用。只改模型 ID 可能使原有工作流拒绝请求或提前停止。

- 输入：模型 ID、对话与工具结果历史、工具声明、effort 和 max_tokens；升级测试应固定提示和工具响应。
- 输出：文本、工具调用及对应的停止原因、用量；推理显示行为与返回形式看显示设置。

## 流程
1. **检查旧请求**：找出 thinking 禁用、旧 thinking 预算、强制工具选择和修改早前轮次等配置；先核对所用模型和 API 平台的迁移文档。
2. **用只读模拟工具复放**：同一个问题先产生一次工具调用；返回固定工具结果后继续一轮，核对能否得到完整结构化结果。默认不在真实项目上触发工具。
3. **验证预算和恢复**：记录每轮 stop_reason、计费输出 token 与延迟，测试低 effort 和调整后的 max_tokens；再分别检查新线程与带旧历史的续跑。

## 机制
推理始终开启；thinking 消耗输出预算，不应依靠截断或自行改写历史推理块来移植会话。对需要确定性路由的流程，将路由与模型是否主动选择某个工具分开验收。

## 已核实的事实
- **两款已开放，API 标价与各自 5.5 相同**：发布公告列 Opus 5.6 每百万输入/输出 token 为 4/20 美元，Sonnet 5.6 为 2/10 美元；不是每任务费用。 [出处](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- **升级存在明确请求不兼容**：Sonnet 迁移指南列出关闭 thinking、某些强制工具用法及修改过往轮次会报错；需要按来源模型核对。 [出处](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide)

## 局限
- 未跑 API，不将发布方质量演示当作真实任务对比。
- 应用订阅、API 用量与各云接入条件不同；不要把单价比较当作预算预测。

## 工程建议
- 把模型 ID、effort、历史保留策略及工具输入输出纳入运行记录。
- 先比较可解析率、工具回合成功率和成本，而不只是输出主观质量。

核查范围：已查厂商发布公告、Sonnet 迁移指南和 preserved thinking 文档；未复现质量评测。

- [Anthropic 正式发布](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- [Sonnet 5.6 迁移指南](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide)
- [Preserved thinking 文档](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking)
