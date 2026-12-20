# Vercel HarnessAgent v2：把编码Harness接入可恢复执行

- 类型：capture
- 审阅状态：草稿
- 待修订：false

## 问题
模型/CLI会话可恢复不等于长训练或Runner副作用可恢复；跨进程崩溃容易造成重复任务和假完成。

## 输入
Claude Code、Codex、fx、OpenCode或Pi等既有harness；稳定agent id；durable World后端（Vercel、本地或Postgres等）。

## 输出
跨进程持续的agent session/run；无World则仍是非持久执行。

## 流程
### 选择harness适配器
通过统一HarnessAgent接口接入已有Claude Code/Codex等harness，不重写模型调用层。

### 绑定稳定ID与World
给agent稳定id并把durable World传给构造函数，运行状态写入持久后端；省略World时不会获得耐久恢复。

### 崩溃恢复
进程崩溃或短暂错误后从持久后端继续session；恢复结果仍需由外部Runner核对。

### 工程验收
先用无GPU任务故意杀进程，检查是否重复副作用、artifact id和最终输出，再接Ubuntu/4090训练。

## 关键机制
轻量World规范保存跨进程运行所需状态，HarnessAgent以适配器统一不同编码harness；这是会话/工作流耐久层，不是GPU检查点层。

## 结果与证据
- **v2提供durable execution，并支持Claude Code、Codex、fx、OpenCode和Pi适配器。** 证据：Vercel 2026-12-16官方发布说明。（[https://vercel.com/changelog/harnessagent-v2-durable-execution](https://vercel.com/changelog/harnessagent-v2-durable-execution))
- **无World时运行保持non-durable，v1 session不能直接恢复到v2。** 证据：Vercel更新说明。（[https://vercel.com/changelog/program-agent-harnesses-with-ai-sdk](https://vercel.com/changelog/program-agent-harnesses-with-ai-sdk))

## 局限
- API仍处于experimental阶段，版本间可能有破坏性变化。
- v1和v2需要同时升级适配器并启动新session。
- 没有用户Mac+Ubuntu+4090环境的测试，不能声称训练恢复或exactly-once。

## 工程备注
- 把receipt→turn→Runner process→checkpoint→validated artifact分成独立状态。
- 先做无GPU崩溃/恢复和幂等测试，成功后再连接训练主线。

## 原始来源
- [HarnessAgent v2 durable execution](https://vercel.com/changelog/harnessagent-v2-durable-execution)
- [HarnessAgent adapter update](https://vercel.com/changelog/program-agent-harnesses-with-ai-sdk)

## 阅读范围
已读Vercel两篇官方发布说明；未安装SDK或执行崩溃恢复测试。
