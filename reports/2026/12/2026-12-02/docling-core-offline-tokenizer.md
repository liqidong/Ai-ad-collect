---
type: capture
review_state: 草稿
pending_revision: false
---

# Docling Core v2.109.0：离线切块要同时固定 tokenizer 和 token 上限

核查：2026-12-02T00:00:19.763Z。核对发行条目和两个合并 PR 的设计、分支行为和测试说明；工程验收为建议，未运行。

## 问题

文档解析模型放到本地并不保证 RAG 切块可以离线运行：切块还需要 tokenizer。旧版也容易把模型最大序列长度直接当正文预算，没有为特殊 token 留空间。

## 输入 / 输出

- DoclingDocument、指定的 Hugging Face tokenizer ID 或路径、本地 artifacts 目录、可选显式 `max_tokens`。
- 加载 tokenizer 及可用的正文 token 上限，交给 chunker 生成块。缺失、空目录、损坏目录有不同处理，不会生成向量。

## 流程

1. **准备构建产物**：先在受控联网的构建阶段下载 tokenizer 和配置（不含模型权重），固定来源版本与本地清单，目录为 `<artifacts_path>/<org>--<name>`。可由显式参数或环境配置指定根目录。
2. **运行时解析本地资产**：本地目录正确时只读本地文件；缺失或为空会预警后退回 Hub；目录有内容但无法加载时报错。离线机器应加启动前检查，并在断网环境做删除文件的反例。
3. **计算有效 token 预算**：已知本地目录可读取 tokenizer 配置来推导上限。自动推导时为特殊 token 预留长度；显式值不改。用向量端实际 tokenizer 和特殊 token 设置重新计算切块长度。

## 机制

v2.109.0 的 #1089 将 chunker 的 tokenizer 缓存变为可明确定位的发布依赖；#1084 修正自动长度计算。两条独立变化一条处理离线供应，一条处理 embedding 输入边界。

## 作者证据

- **支持本地 tokenizer，但配置不是强制断网**：#1089 在本地路径存在时使用 local_files_only；空／缺目录仍尝试 Hub；上游有本地加载与损坏目录测试。 [原始证据](https://github.com/docling-project/docling-core/pull/1089)
- **自动正文预算在 MiniLM 示例从 256 减为 254**：#1084 的上游单测对样本检查包含特殊 token 后不超过 256；PR 说明旧主分支样本有 12 块不符合。显式 max_tokens 不变，不代表所有 embedding 模型都是 254。 [原始证据](https://github.com/docling-project/docling-core/pull/1084)

## 限制和未知

- 仅核查 docling-core 正式版本与合并说明；不保证同日任意 docling-serve 镜像已配齐 tokenizer，未做本地断网复现。
- 块边界变化可能影响 chunk ID 或增量索引，是否重建应先比较实际语料，不把此修复当检索质量提升证据。

## 工程建议

- 最小验收：断网启动，用同一正文、同一 tokenizer 版本和 254/256 临界样例比对旧新块边界，记录最终序列长度与稳定的来源定位。删除本地资产时要能明确定位缺失，而不是因为环境恰好有下载缓存而假通过。

## 来源

- [正式发行 v2.109.0](https://github.com/docling-project/docling-core/releases/tag/v2.109.0)
- [本地 tokenizer 实现与测试](https://github.com/docling-project/docling-core/pull/1089)
- [特殊 token 预算修复](https://github.com/docling-project/docling-core/pull/1084)
