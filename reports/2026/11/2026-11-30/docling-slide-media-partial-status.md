---
type: capture
review_state: 草稿
pending_revision: false
date: 2026-11-30
id: docling-slide-media-partial-status
---
# Docling v2.154.0：幻灯片有输出，不再意味着嵌入媒体已转完

核查时间：2026-11-30T00:02:21.930Z

核对 11 月 26 日 Docling 正式版本、两个合并 PR 的实现差异以及作者回归描述。非组件整体性能评测，未安装、未复跑。

## 问题
面向入库的文档解析可能保留部分媒体结果，却丢掉超时错误，在整份 PPTX/ODP 上报告成功。只按退出码或 Markdown 非空验收，会把缺失的嵌入语音和视频当作已完整入库。

## 输入 / 输出
- 输入：开启媒体转换的 PPTX 或 ODP；可包含多个幻灯片引用同一个嵌入媒体文件。另一条独立改动针对 Pages 和 Keynote 表格的现代 IWA、旧 XML 单元格。无训练。
- 输出：演示文稿文本、媒体轨及可得的转录或帧；部分媒体结果保留，文档状态可为 PARTIAL_SUCCESS 并保留媒体路径和原始错误分类。iWork 另把原来丢失的表格值转换为文本，不保证原生类型及样式。

## 流程
1. **媒体子任务**：展示文档解析器收集媒体引用、逐嵌入文件调用转换管线；子结果可含部分转录/抽帧，并带状态、诊断与文件定位。
2. **传播部分失败**：父级把子级的 PARTIAL_SUCCESS 诊断转入结果；若缺失诊断则补一条定位信息。一个共享片段不重复记录诊断，各幻灯片仍保留独立引用和来源。
3. **区分内容与验收**：严格模式可让部分失败转换退出非零，即使正文 Markdown 看上去未变。下游按状态与部件位置将问题送复查，不因一处超时抹掉已经读取的内容。
4. **iWork 独立改动**：Pages/Keynote 的两代格式复用 Numbers 已有的值转文本逻辑，让数字、日期、时长、复选框及已存值的公式结果进入普通单元格文本；不重新计算公式或读取存储的数字显示格式。

## 机制
这次主要修的是父子结果的状态传播，不是提升 ASR 准确率；同一个共享资源的错误与每张幻灯片的媒体来源是两个层次。表格项修的是值读取，并不等于表格结构与类型恢复。

## 来源事实与结果
- **PR #5566 作者回归：嵌入视频超时从假成功变为部分成功。** 共享媒体 FFmpeg 超时样例在旧版主线里独立视频是部分成功，嵌入 PPTX 却是成功；改后父级保留 TIMEOUT、ppt/media/media1.mp4、幻灯片和轨道。另一个不可读媒体样例严格退出码 0→1，而 Markdown 字节不变。是 PR 作者结果，非独立复跑。 [原始证据](https://github.com/docling-project/docling/pull/5566)
- **PR #5215 作者样例：补读值不代表复现显示格式。** 旧新版 Keynote 示例与图表夹具的预期文本出现非空数值单元格，依赖存储值。没有表格准确率基准或跨文档成功率可引用。 [原始证据](https://github.com/docling-project/docling/pull/5215)

## 局限与未知
- 仅在相关源文件、转换选项与依赖满足时有用，不等于所有媒体/格式支持；依赖和超时仍然可能失败。非零退出也不意味着产物都应删除。
- 不能把 Docling 的正式发行当作任何下游知识库已经升级或支持桌面原生 iWork；版本、配置及状态采集须各自验证。

## 工程建议（未复现）
- 同一可公开分发的 PPTX 对照 v2.153.0 / v2.154.0：正常片段、故意无法完成的共享片段各一例，验证页面仍保留、诊断只记一次、每页引用可追溯、失败策略生效。把原始错误分类和资产路径保存到入库任务日志。
- 如使用 Pages/Keynote，另建数字、日期、复选框、缓存公式的最小夹具，检查实际文本及值语义，不能只看导出非空。

## 原始来源
- [Docling v2.154.0 正式发行说明](https://github.com/docling-project/docling/releases/tag/v2.154.0)
- [媒体部分成功状态 PR 与回归](https://github.com/docling-project/docling/pull/5566)
- [媒体处理实现 diff](https://github.com/docling-project/docling/pull/5566/files)
- [iWork 表格非文本单元格 PR](https://github.com/docling-project/docling/pull/5215)
- [iWork 表格实现 diff](https://github.com/docling-project/docling/pull/5215/files)
