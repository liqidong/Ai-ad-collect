---
type: capture
review_state: 草稿
pending_revision: false
date: 2026-12-30
verified_at: 2026-12-30T00:07:59.972Z
---

# MeRiTA 0.2：同一人物资产能驱动全身与脸，但远景视线仍须独立约束

## 问题

将同一角色的静态四视图生成可反复驱动的全身资产，需要解决体型、服装和骨架的对齐，以及身体动起来时面部仍静止的问题。MeRiTA 0.1 仅身体运动，12月28日 0.2.0 新增实验性头部工作流：对齐 GNM 人脸、从同一段或同步近景视频提取表情，并把动态脸、口腔、眼睛与既有身体骨架融合为一个 GLB。它是传统网格资产路线，不是 3D Gaussian，也不等价于从多视图照片恢复真实人物的精确几何。

## 输入与输出

**输入**：工作流01：一张角色设定图含前、右、后、左四个相同姿态全身图，每个人像≥800px，约55°外展手臂、分开手指、闭嘴、背景清晰。工作流02：同一工具生成的角色文件夹＋单人无切镜动作视频，要求尽量见全身及足。工作流04 额外需要原始设定图、同起点的人脸近景视频（可选、不同帧率需显式提供）及同一表演者闭嘴中性参考（若开头不是中性）。输入须有合法权利。

**输出**：静态 character.glb、front.png、character.json（版本、校验和、配方）构成可复用资产；普通动态 GLB 包含纹理、221关节（含手指）及动画和旁路JSON报告。头部版约240–420MB，含表情 morph target、刚性眼镜及面部纹理；可选 KHR_animation_pointer 驱动皱纹颜色。不是 Gaussian PLY、SMPL-X 参数训练集或原始高保真脸的恢复。

## 流程

### 1. 四视图→几何及贴图

分割四视角角色图，使用 Pixal3D 多视角生成网格，Hi3D/UltraTex 补几何/纹理；约700k 三角形、4096px纹理为作者典型输出。将结果与正面图匹配，避免由宽衣/大头发拟合裸体模板导致缩小。输出带校验的角色文件夹。

### 2. 全身视频→骨架驱动

SAM 3D Body 转换为骨架姿态。匹配角色自身骨长，从足接触恢复地面运动，约束脚滑、手贴身体、衣服绑权等；不见腿时以站立处理，不是自动还原被遮挡动作。输出 Body GLB。

### 3. 人头几何与多视角外观

工作流04 从设定图提取头部并用 Qwen-Image-2.1 补多张高分辨率正、侧、后及扎起头发参考；Fit Face to Character 将 GNM 对齐已有头部和人脸图，形成融合前脸和原有耳、颈的中间资产。注意生成肖像决定最终脸形和纹理，不是原始身份真值。

### 4. 逐帧表情与视线估计

Follow Face in Video 使用 GLR/GMR 检测 landmarks、sigma、identity、expression、rot；检测覆盖少于半数拒绝。以指定中性照片（重复5帧）或前5帧估计中性偏置，fit_clip 给嘴/眉/先验权重3/5/1.5，扣除中位表情后拟合舌头、眼睑以及演员独立头转。缺失帧短间隔插值，长间隔中部回到静息；当检测后中位人脸高度<200px时 gaze 直接置零。

### 5. 时间轴对齐与局部融合

fit_time 按脸视频与身体动画的名义fps进行线性采样；place_clip 按 merita_first_motion_frame 放置面部序列，长脸片截断、短脸片结束后回静息。Build Moving Face 将脸的表现映射到目标网格、修正身体估计的头部角度，导出 morph targets，补眼、牙、舌、内口腔和纹理细节；Portrait Hair 可选择换头发。默认原身体动画起始0.5秒中性＋1秒过渡，不是原片帧号直接一一对应。

## 原理

关键是把角色身份/静态几何与表演参数拆开，再通过头部局部网格与身体骨骼整合。不是单纯生成新视频；输入动作改变时可重用身体资产。具体看源码 pipeline.py，look() 使用 landmark 置信度和位置/大小一致性，不能保证多人身份；follow_face() 在缺失帧先以最近观测填补再拟合并桥接，对全身小脸主动关闭视线。fit_time 按帧率进行线性插值，actor_turns 用演员身份形状求刚性头转而非目标形状，降低因角色头型不同造成的姿态偏移。与完整可驱动高斯类似的是资产复用和稳定参数空间；其动态脸/头来自 GNM 网格及重新生成肖像，不因存在骨架或 morph 就证明高斯渲染可约束视频扩散。

## 实验与可核查证据

- **作者的普通角色资产规模及头部版体积**：README 报告约70万三角形、4096px纹理、221关节；头部动画GLB约240–420MB。GLTF validator 和 Blender 验证，不是横向身份精度基准。 [来源](https://github.com/Burgstall-labs/ComfyUI-MeRiTA/blob/v0.2.0/README.md#output)
- **对衣服和体型拟合的实际工程反馈**：作者称200余次记录的试验中，原裸体拟合使角色缩小最多约9%，大头发时约25%；改为正面图匹配后最差角色撕裂边数1043→348。作者自报案例，不是公开数据集统计；旧版与新版的身体结果不能归功于 GNM。 [来源](https://github.com/Burgstall-labs/ComfyUI-MeRiTA/blob/v0.2.0/README.md#what-is-new-here)
- **资源与耗时**：Linux、RTX5090 32GB、Python3.12/PyTorch2.9.1/CUDA13.0。5秒视频 Generate约4分钟、Animate 5–11分钟、Full 10–14分钟；04在三个10秒角色测试总耗时11–27分钟（冷启动至GLB），30GB VRAM、22GB RAM（含文件缓存最多37GB）。普通Animate约12GB VRAM、17GB RAM；Generate/Full约27GB VRAM。不是4090实测。 [来源](https://github.com/Burgstall-labs/ComfyUI-MeRiTA/blob/v0.2.0/README.md#known-limits)
- **可直接由固定版本程序确认的小脸条件**：follow_face 的 median face height <200px 令 gaze 全零；覆盖低于50%报错。举例均为确定规则：100帧只检测49帧即拒绝，50帧达到覆盖门槛但不保证质量；199px的中位脸高关闭视线，200px才进入相对中性视线估计分支。并非模型跑分或新实测。 [来源](https://github.com/Burgstall-labs/ComfyUI-MeRiTA/blob/v0.2.0/moving_head/pipeline.py#L126-L170)

## 已知限制

- 只用生成网格、贴图和形变；未验证真实人脸/脸型的毫米精度、稀疏视图 Gaussian-to-Mesh 或跨镜身份稳定。新面部流程会重新生成参考肖像，作者提醒脸可能更宽、侧后颜色可能偏移。
- 脸小于200px时不跟视线，闭嘴/眉眼单侧表演弱化；仅帧率插值无跨设备时间戳同步保证。缺失桥接不是真实遮挡恢复；人群需额外跟踪，长发/辫子不具物理运动，没有衣物仿真，手指受 SAM 3D Body 可见性限制。
- 仅RTX5090实测，04峰值30GB超过4090的24GB；Generate也约27GB。低显存分支未验证。模型需自行下载，部分权重需接受条款。
- 代码 AGPL-3.0-or-later；FLUX.2 Klein base 9B 运行非商业，Qwen-Image-2.1 研究许可；Hi3D商业集成附标注/规模条件，SAM另有许可，完整商用许可未独立核定。不应把代码开源等同所有权重可商业运行。

## 工程建议

- 优先借鉴可复用的头身分支，而非整条模型链重建：保存角色资产哈希、canonical坐标、脸与身体时间偏移、面部逐帧检测覆盖、gaze_followed、桥接段与资源峰值。脚部/手接触另用已有绑定校验。
- 最小公平验证：同一授权角色固定身份几何、同一段3秒动作，同速从正面到侧面，比较全身视频单输入与同起点近景面部驱动，冻结身体骨骼；观察脸高跨200px时视线、闭唇、表情与 head pose，检查左右两相机投影、足/手位置及前后帧。对视频扩散控制另对比同条件灰模渲染与纹理渲染，未有新观感收益不增加步骤。
- RTX4090 首先读源码/检查已有资产格式和可替代权重的许可，不直接运行完整04；若已有相应 GNM 环境，可单测逐帧参数跟踪与时间对齐，而非重新下载大量生成模型。训练/实时速度、真实成片和商业可用性需要另验。

## 核查范围

核查时读取 v0.2.0 发布页、固定版本 README、DEPENDENCIES.md、head_nodes.py、moving_head/pipeline.py 及上一期公开日报。未安装或运行模型，未下载权重或播放作者演示，未独立验证渲染效果；代码级规则与作者测试明确分开。

## 原始来源

- [v0.2.0 正式发布（2026-12-28）](https://github.com/Burgstall-labs/ComfyUI-MeRiTA/releases/tag/v0.2.0)
- [固定版本 README：输入、输出、性能、已知限制](https://github.com/Burgstall-labs/ComfyUI-MeRiTA/blob/v0.2.0/README.md)
- [固定版本头部节点输入输出](https://github.com/Burgstall-labs/ComfyUI-MeRiTA/blob/v0.2.0/head_nodes.py#L169-L246)
- [头部拟合、检测、表情跟踪和视线阈值](https://github.com/Burgstall-labs/ComfyUI-MeRiTA/blob/v0.2.0/moving_head/pipeline.py#L49-L185)
- [面部时间对齐和 GLB 导出](https://github.com/Burgstall-labs/ComfyUI-MeRiTA/blob/v0.2.0/moving_head/pipeline.py#L264-L360)
- [依赖版本、权重路径与授权](https://github.com/Burgstall-labs/ComfyUI-MeRiTA/blob/v0.2.0/DEPENDENCIES.md)
- [0.2.0 原始工作流目录](https://github.com/Burgstall-labs/ComfyUI-MeRiTA/tree/v0.2.0/example_workflows)
