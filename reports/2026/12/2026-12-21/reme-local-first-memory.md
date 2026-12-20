# ReMe：把Agent记忆做成可编辑Markdown，并加入Proactive Runtime

## 核心问题
Agent长期记忆既要可编辑、可备份、可追溯，又要避免整库塞进上下文。

## 输入
对话、资源、实验记录和事件；可选embedding。

## 输出
带frontmatter和wikilinks的Markdown记忆、BM25/embedding索引、行级召回、关系扩展、日记和长期事实；Proactive Runtime输出任务结果与提醒。

## 流程
1. **写入文件记忆**：将对话和资源整理为普通Markdown，保留来源、关系链接和可人工编辑结构。
2. **索引与召回**：先用BM25寻找词法相关行，可选embedding补充语义召回，再通过wikilink扩展关联上下文。
3. **持续提炼**：把每日笔记逐步整理为事实、偏好、流程和关系，索引/生成元数据可重建。
4. **主动运行**：Proactive Runtime按新事件或cron启动任务，委派到Codex等运行时，并把结果和提醒写回工作区。

## 关键机制
核心是Memory as File：持久真相是普通Markdown而非不可读数据库；索引是派生物。这样可以审阅、git备份、迁移和按行引用。

## 结果证据
- 官方README明确支持BM25、可选embeddings和wikilink expansion的line-level recall。（Why ReMe section，https://github.com/agentscope-ai/ReMe#why-reme）
- 官方将Proactive Runtime描述为事件/cron调度、委派Codex并记录结果。（README Proactive Runtime paragraph，https://github.com/agentscope-ai/ReMe）

## 局限
- 记忆写入和提炼仍需验证正确性，不能把自动总结当事实。
- 主动调度的幂等、副作用和权限需要单独测试。
- 未验证与用户现有实验manifest的直接适配。

## 工程记录
- 适合把实验记录分成source、claim、experiment、decision四类Markdown。
- 每条结论保留source URL、commit、数据/权重hash和review_state。
- 先做BM25+wikilink与embedding-only的同问题召回A/B。

## 来源与阅读范围
- [ReMe官方仓库](https://github.com/agentscope-ai/ReMe)

阅读官方README中Why ReMe、Memory as File、Recall与Proactive Runtime段落；未进行本地安装或独立benchmark。

类型：capture；review_state：草稿；pending_revision：false
