---
type: capture
review_state: 草稿
pending_revision: false
---

# Hermes 1.1 的 Python Plugin SDK：将 Agent 扩展变成可离线测试的接口契约

核查日期：2026-12-25（北京时间）

## 核心问题
将任务路由、状态检查、工具调用等逻辑直接写入 Agent 内部或单纯依赖提示词，容易随版本变化、跨 profile 泄漏状态，也缺少可独立测试的接口。Hermes 在 12 月 23 日 v1.1.0 发布中提供统一 Python Plugin SDK，API_VERSION 为 0.1.0-beta。12 月 22 日合并的 PR #173060 是关键实现。

## 输入
Python 插件包（plugin.yaml 与 Python 模块），有类型标注与说明的函数、声明的 hook 或 middleware、自有 profile 配置及获准的服务能力。测试时输入 FakeServices 与固定参数、伪造事件或响应，不需要真实模型。

## 输出
模型可调用的工具定义与校验后的结果、声明的事件处理、权限受控的服务调用、JSON 状态和可检查的离线测试结果。

## 流程
- **1. 定义公开能力**：在插件模块建立 Plugin，用 @plugin.tool 修饰带类型标注的函数；模型提供业务参数，运行时注入 ToolCall 上下文。无上下文需求可省略它，返回 JSON 可表示的结果。
- **2. 审核插件 manifest**：可信代码可用 hermes plugins manifest 生成声明，使用 --check 核对是否同步，再以 validate --require-sdk 检查是否只使用公开 SDK。导入仍会执行顶层代码，并非沙箱。
- **3. 选择正确的运行钩子**：参数修改先于验证/审批；tool.before_call 可以否决或请求人审。执行 middleware 不应在批准后变更参数并复用原批准。观察 hook 不等同拒绝机制。
- **4. 访问 profile 服务**：通过 services.state、settings、sessions、tools、cron 等接口读取当前运行 profile 的数据和状态。MCP 仍需管理员或操作者授予 allowlist，插件的工具调用保持现有审批约束。不要直接读改全局凭据文件。
- **5. 离线测试与生产对照**：在 TestHost + FakeServices 中传入固定数据检查结果、参数错误、钩子返回和清理；异步 setup 用 async 上下文或 aclose 等待任务。随后才在隔离 profile 验证真实执行、审批、取消及跨插件顺序。

## 机制
声明式接口将插件逻辑与宿主服务分离，类型与 JSON 数据使输入输出容易进行确定性测试；旧 register(ctx) 继续兼容，但新 Python 插件建议用 hermes_sdk。测试宿主替代服务，不必运行完整模型请求；这个层级的单元测试与真实跨进程、权限/网络集成测试仍需分开。

## 作者报告与证据
- **版本提供 Python SDK beta，旧插件不要求立即迁移**：v1.1.0 发布说明及 PR #173060 列出插件声明、profile 服务、离线 TestHost；SDK 指南明确 legacy register(ctx) 仍可用。该 PR 于 12 月 22 日合并。（[来源](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0)）
- **离线测试可直接传入参数并获得处理结果**：标记 v1.1.0 的 SDK 文档示例使用 FakeServices 注入 prefix，再检查工具返回值；测试参考指出无效参数触发 ArgumentError。文档示例不是大模型成功率评估。（[来源](https://github.com/NousResearch/hermes-agent/blob/v1.1.0/apps/docs/content/en/developer-guide/plugins/sdk/testing.md)）
- **FakeServices 测试有边界**：TestHost 不模拟跨插件 hook reducer 顺序、plugin_host 子进程 RPC、模型参数修复及真实 middleware；测试文档页仍保留未宣布最低版本的标记，实际可用范围应以固定 tag/版本为准。（[来源](https://github.com/NousResearch/hermes-agent/blob/v1.1.0/apps/docs/content/en/developer-guide/plugins/sdk/testing.md)）

## 局限与未知
- SDK 为 beta，接口可能变更；目前不能把公开 SDK 当作长期 API 稳定承诺。
- 离线测试不证明真实审批、MCP 网络、跨插件组合或生产运行正确。
- 插件包导入会执行顶层 Python；manifest 不是安全沙箱。部分提供者要求进程内隔离设置，需逐项核对。
- 未测试硬件、成本、模型质量或真实用户任务完成率。

## 工程建议
- 先做一个只读的工程产物验收插件：传入虚构任务 ID 和状态，返回明确的成功/未知/失败，不自动启动作业。
- 用合法输入、非法输入、重复事件及中断清理四类单测验证接口；若涉及多个 hook，再做真实隔离环境集成测试。
- 先固定 SDK 版本和插件能力清单；只有确实需要的服务开权限。旧插件从单个无副作用工具开始迁移，比较真实结果再扩展。

## 阅读范围
阅读 v1.1.0 release、已合并实现 PR、固定 tag SDK guide 的声明/服务/迁移章节及 TestHost 测试参考；未安装、执行 SDK 或验证生产插件。

## 来源
- [Hermes Agent v1.1.0 release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0)
- [SDK 合并实现 PR #173060](https://github.com/NousResearch/hermes-agent/pull/173060)
- [v1.1.0 Python plugin SDK guide](https://github.com/NousResearch/hermes-agent/blob/v1.1.0/apps/docs/content/en/developer-guide/plugins/sdk-guide.md)
- [v1.1.0 TestHost reference](https://github.com/NousResearch/hermes-agent/blob/v1.1.0/apps/docs/content/en/developer-guide/plugins/sdk/testing.md)
