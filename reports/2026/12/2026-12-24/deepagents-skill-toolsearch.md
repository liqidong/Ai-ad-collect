---
type: capture
review_state: 草稿
pending_revision: false
date: 2026-12-24
---
# Deep Agents 0.7.56：Skill、延迟工具和子代理的真实耦合

核查时间：2026-12-24T00:01:49.780Z

## 核心问题
Agent 把大量工具延迟加载以压缩上下文时，Skill 中点名工具或子代理继承工具可能失效。另一个边界是启动时固定加载 Skill 是否绕过普通文件读取规则。

## 输入和输出
- 输入：SDK Agent 的 Skill、ToolSearchMiddleware、继承或显式配置工具的子代理、文件系统读权限。
- 输出：按规则可见的工具集合、父子代理工具搜索状态、符合读权限的 pinned Skill 上下文。

## 逐步流程
1. **Skill 先披露工具**：新版调整中间件顺序，使 Skill 中点名的工具可以被带入活动上下文，避免先被延迟搜索隐藏。
2. **对子代理按契约传递工具搜索**：通用子代理和继承父工具的子代理继承父搜索；fork 保留父已查找到的工具；具有独立工具列表的子代理不继承父搜索，显式搜索配置不被替换。
3. **固定加载前检查读取规则**：pinned Skill 的 SKILL.md 在启动期也应用 filesystem read permission；需要批准或不可读时跳过，不能因为预加载而读取。
4. **构造最小回归**：用返回固定字符串的模拟工具和一个点名工具的 Skill，检查主代理、继承子代理、独立工具子代理及 fork 的工具实际可见性；使用虚拟路径验证拒绝读取与需批准情形。

## 机制
变更 #8108 修复了披露顺序和父子工具搜索传递；#8684 把原本读文件动作的权限检查延伸到 pinned Skill 的启动读取。二者都是运行时契约修正，不是更大的模型上下文窗口。

## 来源事实与结果
- 12 月 23 日版本：SDK 0.7.56 发布说明列出工具搜索与技能/子代理兼容修复及 pinned skills 文件读权限修复；PR 包含同轮 Skill 读取与工具搜索、fork 等回归测试说明。 [来源](https://github.com/langchain-ai/deepagents/releases/tag/deepagents%3D%3D0.7.56)
- 边界更明确：独立工具子代理没有默认继承；需要读许可的固定 Skill 会跳过。 [来源](https://github.com/langchain-ai/deepagents/pull/8108)

## 限制
- 仅核查版本与实现 PR，没有本地运行或 token/延迟/成功率对照。
- 工具搜索状态继承不代表网络、权限或进程的持久恢复；权限配置和工具实现仍需独立审核。
- 并非修复所有第三方中间件组合。

## 工程建议（未复现）
- 把本次测试的工具列表、权限规则、父子传递方式记为可检查配置；禁止以 Skill 名称代替授权。
- 固定同一模型、提示与测试输入，记录是否命中指定只读工具、是否越权，以及实际输入 token；先跑合成数据。

## 阅读范围
阅读 0.7.56 发行条目与上述两个实现 PR 的机制、边界和测试描述；未安装运行。

## 来源
- [SDK 0.7.56 release](https://github.com/langchain-ai/deepagents/releases/tag/deepagents%3D%3D0.7.56)
- [工具搜索和 Skill/子代理 PR](https://github.com/langchain-ai/deepagents/pull/8108)
- [Pinned Skill 权限 PR](https://github.com/langchain-ai/deepagents/pull/8684)
