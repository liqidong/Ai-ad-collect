# durable-harness：用Workflow World事件日志恢复Codex/Claude Code会话

## 核心问题
Coding Agent崩溃或跨机器后，如何恢复当前turn并避免重复执行不可安全重放的工具调用。

## 输入
Agent session、模型请求、工具调用、Workflow SDK World和虚拟/沙箱工作区。

## 输出
事件日志化的会话、可恢复turn、steer/prompt/followUp排队语义、跨宿主适配器（Pi/OpenCode/fx/Claude Code/Codex）。

## 流程
1. **建立Workflow run**：每个agent session映射为一个World-backed workflow run，保存对话和turn状态。
2. **记录模型/工具事件**：将模型请求、响应与工具调用写入事件日志，恢复时从日志重建状态。
3. **恢复与去重**：进程或机器崩溃后从日志继续turn，并对不安全工具调用避免再次执行。
4. **宿主适配**：按Claude Code、Codex等宿主区分steer与prompt/followUp在运行中如何排队，避免把一个宿主的语义套到另一个。

## 关键机制
durable World把对话、turn和工具事件外部化，恢复依赖事件日志而非模型上下文；控制消息类型与宿主能力表共同决定可干预性。

## 结果证据
- README声称崩溃后可在另一台机器从事件日志恢复turn，并避免不安全工具调用重复执行。（README opening description，https://github.com/vercel-labs/durable-harness/blob/main/packages/durable-harness/README.md）
- 文档明确标注项目处于0.x experimental，API可能变化。（Experimental note，https://github.com/vercel-labs/durable-harness/blob/main/packages/durable-harness/README.md）

## 局限
- 0.x API不稳定。
- 示例默认使用Vercel Sandbox/virtual workspace，不等于Ubuntu本机GPU进程恢复。
- 未提供用户训练Runner的checkpoint语义、exactly-once副作用证明或4090实测。

## 工程记录
- 只先做无GPU两步文件任务，故意杀进程验证恢复与去重。
- 事件记录必须附host ID、provider PID/start time、artifact path/hash。
- 训练任务仍需自己的checkpoint、幂等键和artifact验收层。

## 来源与阅读范围
- [durable-harness官方README](https://github.com/vercel-labs/durable-harness/blob/main/packages/durable-harness/README.md)

阅读官方README的durable World、event log、experimental note与Sending messages表格；未运行代码。

类型：capture；review_state：草稿；pending_revision：false
