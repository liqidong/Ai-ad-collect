---
type: capture
review_state: 草稿
pending_revision: false
---

# GPT-6.3 Astra：单任务持续推理与按需读视频，分别怎么验收

核查时间：2026-12-13T00:00:03.679Z

## 问题

以往固定推理档位控制单次推理策略，真正跨多轮工具的长任务仍要应用自己保存状态与恢复现场；固定间隔给视频抽帧也容易错过短暂缺陷。12 月 11 日 API 更新分别提供单任务持续推理 beta、以及由模型选片段的视频工具。两项是独立能力，不能把发布时间当成组合验证。

## 输入与输出

- 持续推理：输入任务目标、验收条件和经过允许的工具，Responses 模型 gpt-6.3-astra，加入 hosted clock，设置 reasoning.experimental.persistent.deadline 为 24h，不设固定 reasoning.effort。视频读取另行输入视频引用和检视要求；服务端可用 Files API 文件 ID，客户端用应用识别的 video_id。
- 持续推理返回响应、工具调用及 reasoning_deadline 状态；超期未完成会有 incomplete 与原因。视频读取会产生选段调用及结果、最后给出模型判断；报告应该引用真实读取区间，而不是暗示看过所有帧。

## 流程

1. **先给单任务可检查的目标**：选一个有标准答案、无外部写操作的任务，定义应输出的证据和何时停止。普通固定 high 与持续推理用相同模型、任务输入、工具结果和独立评分。后台请求可以轮询；排队与等待工具也计入截止窗口。
2. **跟随一条可恢复的时间线**：读取 reasoning_deadline 的 UTC 截止时间；普通工具返回或补充指令不重置。储存式续接用前一响应 ID；无状态 HTTP 按文档回放按序输出与加密推理，并继续提供原工具。把业务作业 ID、工具 call_id 和真实结果另存；有副作用的任务重启后，先查真实状态，再决定是否重试。
3. **把到期和续期分开**：超期检查 reasoning_deadline_exceeded；需要续期时遵循显式 configuration_update 流程，而非重复同一顶层参数。客户端与代理的请求超时也要另算，不把 API 截止时刻视为服务承诺。
4. **把视频质检作为独立对照**：自制 12 秒、24 fps 的三镜头测试片，写入已知切点，在非切点处注入短暂缺陷。客户端先按请求回视频时长、尺寸、源帧率和有无音轨，再按 call_id 返指定片段帧或音频；记录每次区间。对照组用同等帧预算；已知切点仍由解码逐帧核对，不交给模型猜。

## 机制

持续推理让单个模型在有截止时刻的同一任务里多次观察、试验和复核；它不是把固定 effort 调到更高，也不接管业务权限、幂等或审计。视频工具把抽帧决策从入口移到工具循环：模型先看信息，再按时间范围、帧率、分辨率和音视频需求请求证据。客户端执行保留原文件，但选出的媒体内容仍会发送给 API。

## 证据与边界

- **正式公告与可用范围**：12 月 11 日公告列出 Astra 模型、Responses 专有 video_read，以及持续推理 beta。指南只列 24h 这一截止配置值；不支持在同一请求叠加固定 effort，也不支持 Responses 内置 multi-agent 与该模式联用。 [出处](https://developers.openai.com/api/docs/changelog)
- **续接与到期是不同事件**：官方生命周期表区分启用、显式更新与普通结果；压缩后即使再出现 activated，也可能是原 UTC 截止。说明示例把第 23 小时发起、第 25 小时才回的工具结果作为超期 400 的例子。 [出处](https://developers.openai.com/api/docs/guides/persistent-reasoning#manage-a-deadline-across-requests)
- **视频读法可查、覆盖率不是全片**：官方网球回放示意第一次弹跳落在抽样帧之间；客户端示例的 1–3 秒区间按 2 fps 返回四帧，结束时刻不包含，音频另给。重复读取的帧和音频要计入用量。此为接口示例，不是视频质检成功率。 [出处](https://developers.openai.com/api/docs/guides/tools-video-understanding)

## 限制

- 未发起付费 API 调用，账户可用性、完成率与成本未实测；官方使用示例不提供等预算质检基准。
- 单次 24 小时是截止窗口而非 SLA，也不是无限自动续期。Responses beta 与 Codex CLI 子代理不等价。没有验证两项新能力在同一请求同时可用。
- 模型可能漏过短闪、错帧或微妙口型；客户端选段不等于全本地推理。私有视频须另行明确授权，不用作首次测试素材。

## 工程验证建议

- 先用可控公开合成样例分别验证两项能力。持续推理比较验收通过率、工具次数、等待和 token；再做一次进程重启模拟，检查是否重复提交业务操作。
- 视频质检记录缺陷命中、定位到帧的误差、总取帧数、各段音频长度和成本；固定切点、A/V 时钟、帧数和批准版本仍依靠独立程序与人工门槛。
- 若现有多代理流程已能稳定交接，先把持续推理当作独立单任务对照，保留旧编排与回滚入口。

核查范围：已核对官方 12 月 11 日发布日志、模型页、持续推理指南的配置、续接及超期章节，以及视频指南的托管/客户端读取、继续会话与计费。未运行 API、未上传视频、未做效果或速度实测。

## 原始来源

- [OpenAI API 12 月 11 日发布日志](https://developers.openai.com/api/docs/changelog)
- [Responses API：Persistent reasoning 生命周期、续接与超期](https://developers.openai.com/api/docs/guides/persistent-reasoning)
- [Responses API：视频读取、采样与计费](https://developers.openai.com/api/docs/guides/tools-video-understanding)
- [GPT-6.3 Astra 模型页](https://developers.openai.com/api/docs/models/gpt-6.3-astra)
