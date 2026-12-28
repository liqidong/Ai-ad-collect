---
type: capture
review_state: 草稿
pending_revision: false
date: 2026-12-29
verified_at: 2026-12-28T23:58:25.903Z
---

# OpenCodeReview v1.15.4：把多 Agent 审查的文件归属与验收覆盖率分开

## 问题与新变化

大型算法仓库一次变更常触碰共享接口、训练入口、数据处理和测试。若完全用 LLM 分组，两个审查 Agent 可能抢到同一文件或因建议顺序不同而重复工作。12月28日发布的 OpenCodeReview v1.15.4 把建议和实际审查归属拆开：模型提建议，本地规则解析唯一 owner，并给其他组有限的只读关联上下文。分组完整不等于审查完成。

## 输入与输出

**输入**：本地 Git diff 的待审文件集、路径、变更行数、代码差异、token 与组大小上限，以及可选 LLM 分组建议。CLI 支持 diff review、scan 和原生模型端点；另有 host-agent delegation 模式，后者使用宿主模型和鉴权，不能自动假定新原生分组算法全部适用。

**输出**：每个选中文件唯一 owner 分组、关联只读上下文、受归属约束的结构化评论，以及覆盖/未审/预算耗尽回执。不是训练产物或图像质量验收，也不是 GPU 作业执行器。

## 流程

1. **本地关系分析**：为每个 diff 统计 churn / token，按文件布局与名称、源码测试或头文件实现配对、直接引用以及词法 declaration/call 线索构建边。明确独立组、单文件或小变更集时可跳过模型分组请求。

2. **建议与唯一归属**：允许模型提出重叠候选。合并本地边和建议边，按证据强弱、建议、文件路径稳定排序。从单文件起尝试合并；跨组每个文件对需有本地合同级线索或模型建议，若两组均达独立审查 churn 门槛，至少需一条直接本地关联。共享接口本身不意味着全部调用方应混成一组。

3. **预算与只读依赖**：校验文件索引合法、无重复、完整，违反约束回退单文件；超限组拆分。关联上下文最多2个文件，预算min(800 tokens,总提示预算10%)，补丁放不下就退为路径指针，而非截成貌似完整的 diff。

4. **评论与覆盖验收**：审查 Agent 定位判断，评论提交按本组 targets 检查路径；改名或唯一定位可以修正，越界拒绝，部分合法则保留合法并告警。任务完成须检查文件覆盖、退出状态和预算耗尽，不能用评论数代替。

## 关键机制

将非确定性建议限制到输入，局部 owner 解析明确责任。v1.15.3 parseGroupingResponse 先出现的重复索引先占；v1.15.4 linkedPartition 使用排序和完整跨边支持约束；validate 保证选中 diff 都有归属并核查大小。relatedContext 标记只读不可信数据，ownedComments 限定评论落点；不是 OS 沙箱或防止模型读取其他文件的安全边界。

## 核查结果与独立算例

- **正式发布与源码已核实。** v1.15.4 于2026-12-28 05:59 UTC 发布，#2468 当日合并；tag 9339d32；代码 Apache-2.0。 [原始来源](https://github.com/alibaba/open-code-review/releases/tag/v1.15.4)

- **作者验证结构稳定性，不等于检出更多缺陷。** PR 报告 macOS arm64/Go 1.27.2，29 packages race test、总体 coverage 91.9%；五文件1,024个无向图及四文件 replay fixture，重排/重复建议0/6文件对成员关系变化。非生产审查质量或节省人工指标。 [原始来源](https://github.com/alibaba/open-code-review/pull/2468)

- **独立小算例说明共有接口归属。** JS 重述简化规则（非执行 Go 项目）：a_client 与 b_client 分别关联 shared_api，两个 client 无相互支持且预算足够。旧先占规则随建议顺序把 shared_api 给 a 或 b；新排序及跨界支持示意两次均为[a_client,shared_api]、[b_client]，不合并。仅说明局部逻辑，不是 OCR 实测。 [原始来源](https://github.com/alibaba/open-code-review/blob/v1.15.4/internal/agent/grouping_resolve.go)

- **实际 PR 一个自动审查回执仍不完整。** PR #2468 的 GitHub Actions 自动评论在 head 70115758cdd199817e21d731c6563c74085e7746：选中12文件，7已审、5因工具轮次预算耗尽未审；8 findings、5条inline发布、3与历史重叠跳过。覆盖58.3%，分组完整不等于审完。此为该次回执，不是所有后续轮次或合并质量的结论。 [原始来源](https://github.com/alibaba/open-code-review/pull/2468)

## 限制及未知

- 词法 declaration/call 不是完整语义或动态依赖分析；跨语言、配置引用、运行时模型和数据路径需额外识别。模型建议内容改变时分组仍可能变化。
- 结构归属与只读提示不等于文件访问权限或评论事实准确；单文件过大和预算耗尽仍需记录。
- 原生 OCR 使用独立 provider/API 鉴权和费用；host-agent delegate 复用宿主鉴权、配额，但不运行完整原生 pipeline。不可把新原生分组能力当作订阅模式已经具备。
- 未独立运行完整 CLI、真实 LLM 或生产仓库，无代码质量、成本、人工时间或GPU流程验收提升实测。

## 工程建议

- 在临时仓库设置训练入口、数据预处理、共享配置、测试的小 diff，保存固定 base/head、每个文件 owner 与只读依赖。重排候选，观察重复/遗漏及文件对成员关系。
- 每个文件或产物记录 selected/assigned/reviewed/skipped/failed、版本、证据位置与哈希。需审对象全部验收或人工批准例外后才进入 done；budget exhaustion 进入待续审，不能通过。
- 先借鉴 owner、跨组只读上下文、未审名单三条机制。复用现有订阅时先核实 delegate 的能力和鉴权；不要未经授权把私有代码发到外部端点。
- 隔离仓库测试 `ocr review --format json --output result.json` 与 `ocr delegate preview` 的实际产物；以人工标注缺陷与未审覆盖率比较，不以评论数或分组稳定直接宣称更好。

## 阅读范围

核对 v1.15.4 发布、PR #2468 作者测试与自动审查回执，阅读新旧 grouping.go 相关部分、新版 grouping_resolve.go、grouping_plan.go、grouping_context.go、grouping_replay_test.go、grouping_resolve_test.go、reviewtask/tools.go 相关实现，以及版本 README 与 LICENSE。运行独立 JS 规则示意，未执行 Go 项目或模型。

## 原始来源

- [v1.15.4 正式发布（12月28日）](https://github.com/alibaba/open-code-review/releases/tag/v1.15.4)
- [PR #2468：变更、测试及自动审查回执](https://github.com/alibaba/open-code-review/pull/2468)
- [旧版分组解析](https://github.com/alibaba/open-code-review/blob/v1.15.3/internal/agent/grouping.go#L299-L357)
- [新版 owner 归属算法](https://github.com/alibaba/open-code-review/blob/v1.15.4/internal/agent/grouping_resolve.go)
- [最终覆盖及预算验证](https://github.com/alibaba/open-code-review/blob/v1.15.4/internal/agent/grouping_plan.go)
- [只读关联上下文](https://github.com/alibaba/open-code-review/blob/v1.15.4/internal/agent/grouping_context.go)
- [评论归属校验](https://github.com/alibaba/open-code-review/blob/v1.15.4/internal/reviewtask/tools.go)
- [回放和分组评测](https://github.com/alibaba/open-code-review/blob/v1.15.4/internal/agent/grouping_replay_test.go)
- [官方使用方式及许可](https://github.com/alibaba/open-code-review/blob/v1.15.4/README.md)
