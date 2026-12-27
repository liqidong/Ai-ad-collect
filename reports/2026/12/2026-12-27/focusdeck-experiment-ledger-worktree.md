---
type: capture
review_state: 草稿
pending_revision: false
date: 2026-12-27
verified_at: 2026-12-27T00:01:49.773Z
---

# FocusDeck v1.1.1：失败实验账本与自动验收，隔离工作树仍会丢掉未入库产物

## 核心问题
算法研发的长任务常走重复的失败路线；多个 Worker 并行时，审阅者又要检查实验是否完成、变更是否正确、模型和日志有没有保存。DeepSeek Harness 的第三方插件 FocusDeck 把任务、失败历史和人类拍板统一管理。12 月 26 日 v1.1.0 新增可检索失败账本、阶段看门狗、按任务 token 熔断和可选 Git worktree 隔离；v1.1.1 增加批量隔离、L2 批准后自动合并以及备份账本。重点不是增加代理数量，而是将已经失败的实验路线提供给后续执行者，并明确代码审批与真正交付的区别。

## 输入
任务标题、用户原始要求、工作目录、事项空间、验收标准及约束；已知失败条目的问题、尝试方案、证据和失败原因；DSH 会话及 Git 仓库（可选隔离）。官方 README 给出 dsh web/desktop 预编译插件安装入口，要求匹配 DSH 版本及 Node 环境；不是 Codex/Claude 的原生插件。

## 输出
包含失败经验的 Worker 首条消息/返工消息，SQLite 中任务和命中计数，L0/L1/L2 审阅信息、等待人工审核或已合并状态；可选 Git branch/worktree 清理结果。模型权重、数据集、运行中 GPU 任务及外部产物并非自动受 Git 保护。

## 流程
### 1. 将失败具体化
记录问题、试过的做法、观察到的错误或回归及原因，持久化为 dead_ends 表。可以由 UI/API/专用工具录入；记录存在不代表其因果归因正确。

### 2. 派发前召回
从最近 120 条记录中，按 Space 匹配 +50、工作目录一致 +35、每个文本词命中 +12 评分，阈值 35；取最多 4 条加入 Worker 首条消息，返工最多 3 条。它是规则检索，不是语义检索或验证过的实验记忆。调用时更新 hit_count；命中不是成功避免的实验次数。

### 3. 机检、复核与超时
运行结束后可做本地 Git/文件存在/占位符机检，独立 verifier 对照验收；阶段看门狗默认 prechecking 45 秒、verifying 180 秒，挂起时取消相应 verifier 并转人工待审，不是自动验收通过。token 计数超过阈值可触发暂停与可追加预算，不能替代实际现金或 GPU 配额。

### 4. 批量隔离与批准
可选创建从当前 HEAD 派生的独立分支和工作目录。v1.1.1 L2 交付批准可启动合并：先在隔离目录 git add -A / commit，在主目录 git merge --no-edit，冲突尝试 abort；合并成功后强制移除 worktree、递归清理剩余目录、删除临时分支。未被 Git 跟踪的 ignored 训练产物不随提交进入主仓。

### 5. 持久状态与迁移
账本和任务数据保存在本地 SQLite；v1.1.1 的 JSON 导出/恢复增加 deadEnds 与 Space 模型配置。备份元数据不等于备份 Git ignored 产物、运行中进程或恢复整个执行环境。

## 机制
该产品把失败经验从 Coordinator 长对话拆成可持久化的小记录，用任务上下文检索并注入 Worker；厂商文档将此与注意力管理相联系。核心区别在于，由规则与持久化结构减少重复信息，而不是把模型变得更聪明。现有匹配算法同目录即可入选，重复文本词也可叠加得分，未强制核对代码版本、数据集、配置、实验前提和结果是否过期。因此应该将召回结果视为有条件的反例提示。对科研产物，Git merge 成功和 artifact 验收是两种状态：前者只证明特定代码树合并，后者要核查权重/日志/指标及独立存储。

## 实际证据
### 作者公布的交付和备份测试
v1.1.1 发布说明称 5 个 Vitest suite 全部 42/42 通过；源码测试中模拟 Worker，检查失败内容进入首条消息、hitCount 增为 1，以及 L2 批准后新代码存在于主仓且临时目录消失。没有看到测量真实算法任务成功率、节省 GPU 小时或实际费用的对照。

[原始实现或测试](https://github.com/ZackO2o/dsh-focusdeck/blob/55cf2907cbb9c7db4f264b0b4eda9396c1ee6b18/tests/v11-features.spec.ts#L195-L240)

### 本次独立最小反例：合并成功却没有保留 ignored checkpoint
在 Linux/Node v24.24.0 下只导入固定版 worktree.ts（未启动 DSH，也未安装插件），创建全新临时 Git 仓库；提交 .gitignore（checkpoints/）及 engine.txt，再用 createIsolatedWorktree 创建隔离目录，修改 engine.txt，写入合成占位文件 checkpoints/dummy.pt。git status --porcelain --ignored 为 M engine.txt 和 !! checkpoints/。调用原版 mergeAndCleanupWorktree 返回 ok=true, merged=true；主仓 engine.txt 内容为 new，但隔离目录已不存在，主仓也没有 dummy.pt。仅 1 次合成测试，不涉及真实模型、用户数据或生产仓库。

[原始实现或测试](https://github.com/ZackO2o/dsh-focusdeck/blob/55cf2907cbb9c7db4f264b0b4eda9396c1ee6b18/src/verify/worktree.ts#L82-L143)

### 同目录命中不等于同实验条件
固定版评分函数的目录匹配直接达到阈值 35；没有强制实验版本和输入一致。源码可验证这是召回命中计数，不是实际避免失败或节省 token 的反事实实验。

[原始实现或测试](https://github.com/ZackO2o/dsh-focusdeck/blob/55cf2907cbb9c7db4f264b0b4eda9396c1ee6b18/src/bus/store.ts#L1426-L1463)

## 局限与未知
- 第三方小型社区插件，发布包和依赖存在版本要求；未完整安装运行，未复跑作者 42 个测试，也未连接真实 DSH、消息渠道或生产任务。
- 许可为自定义 MITNC-1.0，含针对 Anthropic 的排除和衍生传播条件，另有独立用户选择工具条款。不能视为标准 MIT；跨模型集成前需确认许可适用性，不建议直接复制进跨模型工具链。
- 现有失败记录结构对过期证据、不同输入、不同优化目标缺少硬校验；召回条目不能据此禁做所有类似实验。
- 自动合并与强制清理对 ignored 数据、模型中间权重、未保存日志有明确风险；合并失败的冲突处理和其他异常场景本次未完整验证。
- Token 计数、停滞提醒、SQLite 状态和真实执行状态不同；未验证 GPU 作业重启、幂等训练、现场多个 Worker 的并发数据保留或远程审批安全。

## 工程建议（未实测的接入方案）
- 可借鉴机制而不安装插件：用 experiment_id、task_id、commit、config_hash、data_hash、输入/输出、指标差值、复现命令、失败原因及证据路径形成结构化失败账本；按实验前提匹配，并给出可回退/复验条件。
- 首轮对照用两个已有失败的合成任务，加入版本变化的第三个任务，核对是否把旧结论错误提升为新版本的硬约束；仅看真实避免的重复运行次数和最终验收，不把检索命中当收益。
- 工作树只承载代码；训练权重、样例、视频、日志和评估表保存在仓库外独立 artifact 目录。任何自动清理前先校验 manifest、hash、可读性和保留策略，待独立验收后再批准清理。

## 阅读范围
已阅读固定版 55cf2907cbb9c7db4f264b0b4eda9396c1ee6b18 的 README、许可、架构文档、package.json、dead_ends 数据/匹配函数、runtime 对应派发/返工/看门狗/隔离段、worktree.ts 全文及 v11 对应测试段；打开 12 月 26 日两个官方 Release。独立最小测试仅执行原 worktree 函数及合成 Git 目录；未安装运行插件或完整测试套件。

## 原始来源
- [FocusDeck v1.1.0 发布（12月26日）](https://github.com/ZackO2o/dsh-focusdeck/releases/tag/v1.1.0)
- [FocusDeck v1.1.1 发布（12月26日）](https://github.com/ZackO2o/dsh-focusdeck/releases/tag/v1.1.1)
- [固定版说明](https://github.com/ZackO2o/dsh-focusdeck/blob/55cf2907cbb9c7db4f264b0b4eda9396c1ee6b18/README.md)
- [失败账本召回实现](https://github.com/ZackO2o/dsh-focusdeck/blob/55cf2907cbb9c7db4f264b0b4eda9396c1ee6b18/src/bus/store.ts#L1378-L1463)
- [派发、审核及看门狗实现](https://github.com/ZackO2o/dsh-focusdeck/blob/55cf2907cbb9c7db4f264b0b4eda9396c1ee6b18/src/app/runtime.ts)
- [Git worktree 实现](https://github.com/ZackO2o/dsh-focusdeck/blob/55cf2907cbb9c7db4f264b0b4eda9396c1ee6b18/src/verify/worktree.ts#L82-L143)
- [作者测试用例](https://github.com/ZackO2o/dsh-focusdeck/blob/55cf2907cbb9c7db4f264b0b4eda9396c1ee6b18/tests/v11-features.spec.ts)
- [许可原文](https://github.com/ZackO2o/dsh-focusdeck/blob/55cf2907cbb9c7db4f264b0b4eda9396c1ee6b18/LICENSE)
