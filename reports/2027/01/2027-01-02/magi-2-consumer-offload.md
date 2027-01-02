---
type: capture
review_state: 草稿
pending_revision: false
date: 2027-01-02
---
# MAGI-2 与单卡 offload：482B 模型可跑，不等于可以高效或合规替换现有视频模型

核查范围：核查了1月1日官方 README 固定提交 c906d4f、HF 文件与提交历史、LICENSE III/V.2、entry.py 参数与跳过分支；读了12月29日单卡移植固定提交51c968e 的 README 和 fastio.py 关键实现，以及1月1日 ComfyUI 固定提交 aeea262 的 attention 文档。未找到可确认对应最新基础权重的完整训练论文/实验表，未下载权重、生成视频或执行 GPU benchmark；所有数值为发布方或移植作者的报告，计算下界为整理者推算。

## 核心问题

视频生成系统常希望在有限显存中支持多角色参考、原声、动作参考和较长片段。12月28日公开的 MAGI-2 基础权重与推理代码扩展了可用模型范围，12月29日出现单卡改造，1月1日官方补 ModelScope 入口、第三方 ComfyUI 持续迭代。真正需要区分的是：官方全精度的硬件需求、社区低显存的性能代价，以及输出能否作为其他模型的训练数据。这不是 MAGI-2.5 的开源权重报道。

## 输入

官方支持 T2V、I2V、R2V。T2V 输入文本，I2V 可加入首帧；R2V 的 ordered reference_groups 可分别绑定图片、视频（可带单独音轨）或音频，并由 ref_1、ref_2 等引用。单请求最多50图、10视频、10独立音频；每条视频及独立音频2–30秒，同类总长度各最多60秒；参考视频按12.5fps、约896×512面积读取，并不等于所有输出帧都有高清对应约束。训练数据明细与完整训练配方未由本次所读开放材料确认。

## 输出

原生档位540p/720p，25或12.5fps；16:9 分别896×512和1280×720，输出H.264/AAC MP4，音频44.1kHz立体声。官方16步、无CFG；没有独立超分或补帧阶段。输出是合成视频及音频，不是人脸参数、三维人体、可配准的多视图或时序 Gaussian 资产。

## 推理流程

### 1. 固定模型、请求与素材绑定

下载官方 41 shard Transformer、Qwen3.5-27B 文本编码器、Wan2.2 VAE、EAR 音频 VAE 及 Turbo-VAED。记录模型版本、ref 编号/实际文件、seed、尺寸、秒数、fps。参考组按顺序解析，超限会拒绝。非参考模式可选外部 LLM 生成结构化 caption；`--no-enhance` 可禁用，R2V 原样用 prompt。

### 2. 编码与构建统一条件

首 GPU 按需载入文本编码器，视频/图像及音频分别编码为 latent；参考条件分发至各设备。视频、音频和文本 token 处于共享序列与共同时间轴，便于模型联合估计而非后期简单对口型。

### 3. Transformer 联合去噪

40层、hidden 6144；中间36层为 MoE，每头256 experts、每 token 选8，头尾各2层 dense。总参数482B、每 token 约27B激活。官方各 GPU 持有权重分片并每一步参与；16步预测视频与音频 latent。稀疏计算不表示仅27B 权重需要驻留。

### 4. 单卡社区路径：量化与分层流式加载

shi3z 的 NVFP4 port 将分层权重从 NVMe 搬入主机 pinned 内存，再进 GPU。fastio.py 对齐文件区间，os.open(... O_DIRECT) + preadv 预读下一层到双缓冲，由线程池并行读取，当前层继续计算；取代经 page cache 再拷贝的路径。需要足够 RAM、SSD 与吞吐，读盘和数据搬运成为新的瓶颈。另一社区 ComfyUI 实现使用分块加载与 INT8 或稀疏 attention，数值近似应独立考核。

### 5. 解码、导出、批处理验收

首 GPU 用 Turbo-VAED（默认）或 Wan VAE 解码图像，EAR VAE 解码声音并 mux MP4。官方 --samples 允许一次加载多条请求；--skip-existing 仅检查目标文件存在，不验证帧数、音轨、完整性或输入版本，故项目层需要独立记录并重新读回。

## 关键机制

核心是将存储量、活跃计算及条件带宽拆开。MoE 降低每 token 运算而非自动减小权重文件；BF16 原版需约965 GB Transformer，配套模型总和约1024.8 GB。单卡量化、分层搬运通过以 RAM/磁盘/时延换显存使推理成为可能。第三方 direct-I/O 测试测得每步约238GB读取；若稳定5.3 GB/s，纯读取下界约44.9秒，正好解释实测44–45秒。这是给定设备与读盘模式的算术估计，不是其他卡的通用速度。注意多个 references 在模型内都是软条件，不是明确的角色层、可编辑骨骼或像素级锁定。

## 结果（来源实测，非本次复现）

- **官方开放的是基础权重及推理，非消费级全精度方案。** 发布方 README：8张约240GB GPU；每张约146GB BF16 权重，首卡峰值约195GB，30秒720p25fps约233GB。HF 文件目录显示965GB。官方没在该 README 给出可直接比较 H3 的身份、几何、口型定量消融表。 [来源](https://github.com/SandAI-org/MAGI-2/blob/c906d4fed57d0fd73ba3feabda034951e2b66085/README.md)
- **单张 RTX 4090 的 NVFP4 移植已有作者实测，I/O 改造有效。** RTX 4090、Ryzen 9 9950X、59GB RAM、NVMe、Torch 2.13，848×480、5秒、默认12.5fps、16步：12.3分钟、峰值16.1GiB allocated；禁用 direct I/O 19.3分钟。Nsight 单个稳态步68.1→44.6秒，吞吐3.35→5.36GB/s，GPU空闲无 kernel/copy 33.6→10.2秒；GPU kernel 工作时间几乎不变23.7→23.8秒。因此是储存搬运改善，不是模型质量改善。单样本、声音均值−34.6dB，作者未听音轨，未比较 BF16。 [来源](https://github.com/shi3z/magi2-4090/blob/51c968e746eae956ba79f3200eeb6a656a62146e/README.md)
- **另一个 ComfyUI 工程记录了不同 attention 的端到端耗时。** 固定 entropack_perexpert_3.4b_sharded、1024×576 5s@25fps、8步、seed42、RAM budget100GB、SSD读101GB/步。作者表内 Default+BF16 cold incl decode 14m20s，Mamad+BF16 10m30s，Mamad+INT8 9m30s，Spark30%+INT8 8m45s，均报16.45GiB峰值。它们量化、分辨率、步数不同，不能与前一组直接认定谁更快；也没有成片盲测证明近似 attention 对身份/口型无损。 [来源](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/aeea26265a498f130123e1a9bcea48b53db71134/ATTENTION.md)

## 限制

- 非完全开源许可：官方代码和权重社区许可证，III要求商业行为事先书面许可（包含营利机构内部评价），V.2明确限制用模型、衍生模型、输出和合成数据训练或改进其他 AI 模型，除非事先得到专门书面许可。衍生模型非商用例外不等于能训练任意其他模型。具体用途需核实权利方条款。
- 官方无本次核实的训练代码、训练数据清单或完整训练论文；只按推理文档及源码解释，不拿早期 MAGI-2 Preview 研究当作当前权重训练细节。
- 单卡测试由第三方作者自行报告，非本文实测。NVFP4 port 5秒 T2V；540p/720p、25fps及超过5秒在其 README 尚未跑，I2V仅1秒2步 smoke；测试89通过5失败，音频质量未知。
- 另一 ComfyUI 4090 文档记录的是单种测试配置；稀疏/低位 attention 可能改变模型输出。不同分辨率、位宽、采样器、RAM 和 SSD 不能直接比较；无同条件 H3 对照。
- 可生成多参考视频不等于一致的物体接触、跨视角身份、固定表演或高清口型，未确认任一方法能保证这些约束。

## 工程建议

- 如果目标是用生成数据训练或改进其他模型，先核实许可证。没有明确书面授权，不将本模型输出、特征或合成视频输入独立高斯/数字人训练流程；不要把社区量化许可当成放宽上游条款。
- 适合做公开机制研究：比较直接 I/O、双缓冲、预取命中率和 GPU 计算重叠；在合规且已有硬件预算前提下以无个人素材的短 T2V、固定 seed 做端到端 smoke。先检查磁盘容量、实际 SSD 顺序读取、RAM 和 VRAM；没有授权或足够资源则仅研究源码。
- 独立于模型选择，批处理用 request_id、模型/条件哈希、完成态/原子输出及 FFprobe 验证替换仅 exists 检查。一个存在的截断 MP4 不应被计为完成。
- 保留当前生产生成路径，未有同预算画质、说话人绑定、侧脸、遮挡、多镜连续性证据前不作替换结论。对可运行与效果合格分开验收。

## 原始来源

- [MAGI-2 官方推理说明（1月1日 ModelScope 更新）](https://github.com/SandAI-org/MAGI-2/blob/c906d4fed57d0fd73ba3feabda034951e2b66085/README.md)
- [权重目录：41 shards、965 GB](https://huggingface.co/sand-ai/MAGI-2/tree/main)
- [权重提交历史：12月28日首发、29日和1月1日文档更新](https://huggingface.co/sand-ai/MAGI-2/commits/main)
- [官方入口与存在即跳过的批处理逻辑](https://github.com/SandAI-org/MAGI-2/blob/c906d4fed57d0fd73ba3feabda034951e2b66085/inference/pipeline/entry.py#L104-L130)
- [MAGI Model Community License v1.0（III、V.2）](https://github.com/SandAI-org/MAGI-2/blob/c906d4fed57d0fd73ba3feabda034951e2b66085/LICENSE#L33-L61)
- [第三方 RTX 4090 NVFP4 复测报告（12月29日）](https://github.com/shi3z/magi2-4090/blob/51c968e746eae956ba79f3200eeb6a656a62146e/README.md)
- [双缓冲、O_DIRECT、异步预读实现](https://github.com/shi3z/magi2-4090/blob/51c968e746eae956ba79f3200eeb6a656a62146e/fastio.py)
- [第三方 ComfyUI 3090/4090/5090 attention 文档（1月1日固定版本）](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/aeea26265a498f130123e1a9bcea48b53db71134/ATTENTION.md)
- [第三方 ComfyUI 使用约束与模型文件](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/aeea26265a498f130123e1a9bcea48b53db71134/README.md)
