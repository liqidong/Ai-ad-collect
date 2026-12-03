---
type: capture
review_state: 草稿
pending_revision: false
---

# Docling 2.156.0：Mac 文档解码提速，但默认结果可能变

核查时间（UTC）：2026-12-03T23:57:45.251Z。核对 2.156.0 正式发行及默认预设、MTP 两个合并 PR 的机制、兼容条件、基准设置和输出差异；无本地复跑。

## 问题

文档入库要兼顾速度和结构稳定性。升级同时替换默认视觉模型和标记格式，又可能在 Apple Silicon 上改变解码处理，不能把变化混成一个速度数。

## 输入和输出

- 输入：PDF 页面；Docling VlmPipeline；Apple Silicon 上的 MLX 视觉推理后端；Granite Docling v2 预设。
- 输出：模型生成的结构化文档与导出的 Markdown 等。加速针对生成 token，不等价于整本文档处理时间或入库吞吐。

## 流程

1. **固定预设与依赖**：2.156.0 将默认 VLM 预设从 Granite Docling 258M（DocTags）切换到 v2 500M（DocLang），老预设仍可显式指定。此变更针对 VLM 管线。
2. **候选生成与验证**：当 mlx-vlm ≥ 0.8.2 且支持该模型的 MTP 时，用检查点内的三个多 token 预测头提出候选，再由主模型验证。模型预设启用该路径。
3. **兼容回退与验收**：若后端不能拆出对应预测头，如 mlx-vlm 0.8.1，则记录并回退到普通解码。用同一视觉模型、输入和确定性参数保存两种解码结果，逐项比较而非只看字符相似率。

## 关键机制

新默认模型与 MTP 加速是两个变量。即使验证式推测解码在算法层面不应替代主模型判定，具体实现中接近并列的 token 也观察到了分歧；布局或标记的早期变化会传播到后续输出。

## 作者结果

- **作者报告 MLX 500M 解码约 1.37×**：合并 PR 在 Apple Silicon、单页 batch 1、温度 0、4 份 PDF 共 12 页，将 500M 的 256–260 token/s 提高到 347–351 token/s。 [原始证据](https://github.com/docling-project/docling/pull/5695)
- **可重复，但切换路径不保证字节相同**：同设置重复四轮结果一致；500M 的报纸样本开关 MTP 后 Markdown 相似度 92.98%，PR 也给出文本/列表标记分歧。 [原始证据](https://github.com/docling-project/docling/pull/5695)

## 限制和未知

- 样本小，不能当作自己的 M1 Max 或中文扫描件结论；没有独立运行。
- 文档光栅化、模型加载、序列化、嵌入和索引时间不是这些 token/s。
- 默认模型切换的影响需与 MTP 单独核查。较旧 Python 或 Transformers 环境可能需要显式选原预设。

## 工程建议

- 在固定 PDF 小包上分三组：明确指定老预设；v2 500M 禁用 MTP；同一 v2 500M 启用 MTP。锁 Docling、模型 revision、mlx-vlm 与序列化版本。
- 留存逐页 Markdown、结构化表格和定位坐标；先比较标题层级、单元格、公式、切块 ID 和引用页，再对比端到端冷/热时间与峰值内存。若影响检索回归，固定旧路径或做版本化重建。

## 原始来源

- [2.156.0 正式发行](https://github.com/docling-project/docling/releases/tag/v2.156.0)
- [作者解码对照与差异样例](https://github.com/docling-project/docling/pull/5695)
- [默认预设与兼容性变更](https://github.com/docling-project/docling/pull/5693)
