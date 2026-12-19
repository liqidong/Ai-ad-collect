---
type: capture
review_state: 草稿
pending_revision: false
---

# Claude API 的 MCP 工具现在能回传图片：审片先验收到证据

核查：2026-12-19T00:03:32.218Z

## 问题
视觉流水线的渲染和质检工具此前往往只回文本、路径或指标；模型无法直接看到遮挡、轮廓、接切或图表。12 月 18 日 Anthropic 宣布远程 MCP 连接器支持图片结果测试版。新意是服务端工具调用返回的图像进入模型和 API 记录，不是模型首次具备读图能力。

## 输入和输出
Claude Messages API、唯一的 MCP beta 头 mcp-client-2026-11-21、可信远程 HTTP MCP 服务，以及工具返回的图像与简短产物元数据。直接连接器不能直接接本机 STDIO。

API 返回 mcp_tool_result，可同时含文本和 base64 image 子块。若图像被省略，返回文本提示；因此工具调用成功与实际收到像素要分别记录。

## 流程
- **产物生成**：用现有渲染/审片工具输出合成 PNG 缩略图。另输出 artifact_id、镜号、帧号和画面尺寸，避免通过模型猜图片对应哪个版本。
- **工具传递**：在兼容的 API 和模型上只选新版 MCP beta 头。远程工具返回后，Claude 可收到图像；图片会先抵达 Claude，因此只连接可信服务，不用此模式实现客户端上传前审查。
- **结果核验**：按顶层 type 寻找 mcp_tool_result，再识别非错误结果中的 image 子块，不把首个块或一段文字当图像。应用日志只保留必要元数据，不复制整段 base64。
- **多轮复核**：后续请求按官方约定保持原 assistant 消息与同一 beta 头；传回旧图也占图像限额。没有像素时转人工或回到应用侧独立桥接，不让文字代替审片。

## 机制
旧 MCP beta 头仍有工具列表钉住等能力，但不等于图片返回。新版在工具结果内传递像素；这让审片可把图和工具调用对应起来，但不提供图片真实性、版本正确性和审片结论的保证。

## 官方证据
- 发布范围是 API 连接器测试版：12 月 18 日发布说明与 API 文档均确认；不是 Claude Code 权限更新或所有平台默认开启。 [原文](https://platform.claude.com/docs/en/release-notes/overview#december-18-2026)
- 同一响应允许文本与图片并存，省略时以文本替代：官方示例展示 mcp_tool_result 下并列的两类子块，并明确继续对话需保持原回复与新版头。文档未报准确率、耗时或成本对照。 [原文](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector#get-images-from-mcp-tools-beta)

## 限制
- 工具报错、旧 beta 头、Claude Mythos Preview / Claude 4.7 或更早，以及 Azure 托管的 Foundry 部署会省略图像。
- 图片过小、过大、过多、动画、回退模型、清理工具结果及部分工作区策略也可能触发省略。不要依赖提示文字的固定措辞。
- 不是视频时序理解、颜色验收或几何真值；没有平台实测，未调用 Claude API。

## 建议而非实测
- 用两张无敏感内容的合成接切缩略图测试：一张包含可人工核对的身份标记，另一张有明确动作边界。对照新版头、文本-only 工具和图像缺失，不用生产素材。分别记录工具状态、收到的图像数、镜头 ID、可判定结论和人工复核。
- 通过标准：需要两帧但只有一帧时必须标记证据不足；不要让视觉描述覆盖人工最终选片。可把色卡、掩膜或同相机 A/B 渲染作为通用工程输入。

已核查 12 月 18 日发布说明及官方 MCP 连接器图片返回、兼容性、省略条件与多轮示例。未执行 API、上传数据或复现模型效果。

## 来源
- [Anthropic 12 月 18 日发布说明](https://platform.claude.com/docs/en/release-notes/overview#december-18-2026)
- [MCP 图片返回与后续对话](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector#get-images-from-mcp-tools-beta)
- [API 省略图片的条件](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector#handle-images-that-the-api-leaves-out)
