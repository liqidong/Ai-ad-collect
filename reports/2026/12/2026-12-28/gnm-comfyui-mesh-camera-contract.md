---
type: capture
review_state: 草稿
pending_revision: false
date: 2026-12-28
verified_at: 2026-12-28T00:01:43.232Z
---

# GNM 进入 ComfyUI：轻量头部网格可导出，但相机参数与真实纹理要分清

## 问题与新变化

12月17日 Google 开放 GNM Prediction，已可从单图或视频拟合参数化头部；12月27日第三方首次提供 ComfyUI 三节点封装，降低获得一个可预览和导出的人头几何代理的门槛。增量是工程接口与依赖裁剪，不是新的重建算法。要用于多视角对齐、静态人头网格或视频灰模引导，必须区分预览坐标与原相机坐标、估计相机内参与实测内参，以及分区颜色与真实人物 RGB 纹理。

## 输入与输出

**输入**：一张授权 RGB 肖像（批量仅取第一个图像；检测多张脸时取第一框）；GLR vit_large 或 edge_xxs；GMR vit_large；LiteRT CPU/GPU delegate；固定的 GNM v4 HEAD 模型。源码没有自定义标定相机输入，也没有每帧脸身份跟踪。

**输出**：FILE_3D_GLB 可直接接 Save3DAdvanced；MESH 提供顶点、三角面、法线及可选顶点颜色；params_json 提供 identity、expression、axis-angle rotations、translation、图像尺寸、估计内参及 centering_offset。默认三节点图仅把 GLB 连到保存节点，另两项未连接；GLB 本身是单帧姿态下的三角网格，不含蒙皮、动画或从照片采样的 UV/RGB 纹理。

## 流程

1. **图像与检测**：ComfyUI IMAGE 的第一个图像转为 uint8 RGB；GLR IterativeDetector 发现脸框；无框报错，取第一个候选框构造 GMR ROI。这里不是独立视频跟踪器。

2. **GMR 参数回归**：用图像宽高构造缺省相机内参（上游 60° 对角视场角、主点取图像中心），映射到 ROI 坐标传给 GMR；输出身份、表情、关节轴角和根平移。没有从用户真实相机读取标定矩阵。

3. **头部网格生成**：GNM NumPy 模型以预测参数产生在相机空间中的顶点与固定拓扑三角形；眼口细部来自 GNM 的参数化解剖模型，不是新训练出的个人高斯。默认绕 X 轴旋转 180°，再以包围盒中心平移，计算法线，可选使用语义分区顶点颜色。

4. **导出与复用**：trimesh process=False 导出 GLB；同时输出原生 MESH 和参数 JSON。GLB 给预览使用；需要相机重投影时应保留原始相机空间几何或连同偏移、内参和图像尺寸保存 JSON；原图颜色的 UV 烘焙、视频拟合、OpenXR 以及骨骼动画需另行实现或使用官方模块。

## 关键机制

封装采用 GLR→GMR→GNM 参数化网格的既有上游算法。轻量化靠跳过全生态的 TensorFlow、notebook、Mitsuba 等演示依赖；模型按 GLR/GMR preset、accelerator、cache_dir 缓存并首次按需下载。默认 auto 会试 GPU delegate，失败转 CPU，因此不能用是否成功作为 GPU 推理已启用的证据。安装器默认指向固定 commit 3a687b72...，但若已装 GNM 就复用；Python 3.11 会忽略上游 Python 3.12 要求、改写 PEP 695 与 shim typing.override，导入失败还会在运行节点时尝试调用安装器。

## 核查结果与独立合成算例

- **首发新能力：单图→原生 ComfyUI GLB/MESH/参数 JSON；不是训练或画质提升。** GitHub API 的唯一首个提交为 2026-12-27T20:07:04Z（北京时间28日04:07）；版本元数据 0.1.0；README 和流程图中 LoadImage→GNMImageToHead→Save3DAdvanced。 [原始实现](https://github.com/baig97/comfyui-gnm-avatar/commit/76e0106766f4f67cb5b584f832d15e275c7e3923)

- **真实纹理未输出，默认预览坐标不能直接与原内参重投影。** nodes.py 中 get_vertex_colors 只传入 GNM 模型、不接输入照片；trimesh 仅收到顶点、三角形、法线与顶点分区颜色。默认 S=diag(1,-1,-1)，v_glb = S·v_cam − offset；JSON 里 K 与原姿态参数仍对应原坐标。用 v_cam=S·(v_glb+offset) 逆变换。 [原始实现](https://github.com/baig97/comfyui-gnm-avatar/blob/76e0106766f4f67cb5b584f832d15e275c7e3923/nodes.py#L280-L370)

- **独立合成算例验证该预览与相机空间区分。** 运行源码坐标转换段，输入四个构造的 3D 点（正深度约0.92–1.05，单位仅作示意）与假设相机 K（fx=fy=1200,cx=960,cy=540）。直接投影预览顶点出现负深度，示例点从 (880,437.14) 投到 (2344.62,-1029.23) px；逆变换后最大坐标误差 7.45e-9，最大重投影误差 8.52e-6 px。只证明转换数学，不是 GNM 重建误差，也未实际执行 trimesh、ComfyUI 或模型。 [原始实现](https://github.com/baig97/comfyui-gnm-avatar/blob/76e0106766f4f67cb5b584f832d15e275c7e3923/nodes.py#L314-L320)

- **K 是缺省估计而非相机校准结果。** 上游 camera.py from_image_sizes 按图像对角线/(2 tan30°) 算 fx=fy，图像中心为主点，再用 ROI 仿射变换更新 K。不能将此 K 当作真实镜头内参进行毫米级精度验证。 [原始实现](https://github.com/google/GNM/blob/3a687b72ddd38fa29e43d01683ab7eca0dcb1dbc/gnm/prediction/predictors/core/camera.py#L48-L107)

## 限制及未知

- 只有一个新公开提交；未找到作者提供同人多角度误差、基准数据、4090 实测或完整可复现模型推理日志，未安装模型及依赖。
- README/pyproject 声明封装 Apache-2.0，GitHub API license 为 null，固定提交独立 LICENSE 路径返回404；上游 Google GNM 有 Apache-2.0 LICENSE；正式分发前核实封装及实际权重许可。
- 无真实 UV/RGB 纹理、无头发全覆盖证明、无视频稳定性或可驱动 GLB 蒙皮验证，不能替代显式 3DGS 外观。
- Python 3.11 修改上游源码，未固定所有依赖；导入失败还能触发安装，非隔离环境有兼容性和可追溯性风险。CPU 回退也会使实际算力与性能不确定。

## 工程建议

- 优先在独立 Python 3.12/近期 ComfyUI 环境，用授权正面、45°、侧脸测试；记录模型版本/哈希、实际 delegate、裁剪 ROI 和真实相机参数。先确认 mesh 与 K 的坐标一致，再评估外轮廓/五官重投影和跨视角顶点偏差。
- 默认工作流补接 JSON 保存；同时导出 center_and_yup=false 的相机空间网格及默认预览版。若需要真实 K，应改节点接受实测内参并沿 ROI 变换传给 GMR，再做标定靶/真人 held-out 视角验证；不得直接将估计 K 代替标定。
- 灰模条件可直接利用其几何和表情参数，但若目标是身份外观引导，必须额外提供人物 RGB 纹理或对齐渲染的高斯 RGB。比较灰头、贴图头和高斯头时固定同一几何驱动、相机、参考时序、生成模型预算；不把网格的着色区域当作本人纹理。
- 采用固定 commit 并记录依赖版本；不在生产生成环境运行会自动安装的节点。若只需 GNM 批处理/视频优化，优先使用官方 GNM Prediction API，避免依赖 ComfyUI 封装。

## 阅读范围

全文核对封装固定提交 README、nodes.py、install.py、requirements.txt、pyproject.toml、__init__.py、实际 workflow JSON，以及上游固定 commit README / camera.py 的关键实现。检查 GitHub API 首发日期和许可证字段；只运行源码坐标变换的合成四点算例（NumPy），未运行 full GNM、GLB 导出或 ComfyUI，未测真实照片/GPU。不是论文全文或新质量基准评审。

## 原始来源

- [第三方封装首个提交（UTC 12月27日20:07）](https://github.com/baig97/comfyui-gnm-avatar/commit/76e0106766f4f67cb5b584f832d15e275c7e3923)
- [GNM 节点：ROI、头部回归、坐标转换、导出参数](https://github.com/baig97/comfyui-gnm-avatar/blob/76e0106766f4f67cb5b584f832d15e275c7e3923/nodes.py#L280-L370)
- [默认三节点工作流](https://github.com/baig97/comfyui-gnm-avatar/blob/76e0106766f4f67cb5b584f832d15e275c7e3923/workflows/gnm_image_to_head_workflow.json)
- [GNM 官方相机缺省内参计算与裁剪](https://github.com/google/GNM/blob/3a687b72ddd38fa29e43d01683ab7eca0dcb1dbc/gnm/prediction/predictors/core/camera.py#L48-L107)
- [安装器与固定上游版本](https://github.com/baig97/comfyui-gnm-avatar/blob/76e0106766f4f67cb5b584f832d15e275c7e3923/install.py)
- [上游 GNM Prediction 官方文档](https://google.github.io/GNM/prediction/)
- [封装 README 与开放声明](https://github.com/baig97/comfyui-gnm-avatar/blob/76e0106766f4f67cb5b584f832d15e275c7e3923/README.md)
