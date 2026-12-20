# AvatarPointillist：单张肖像生成可驱动4D高斯头部，代码已公开但权重仍缺失

## 核心问题
单张肖像如何得到可改变相机、姿态和表情的可驱动4D高斯头部，而不是每次重新生成。

## 输入
一张正面肖像（可带mask）、Pixel3DMM/FLAME拟合、参考FLAME motion；训练端输入校准跟踪的VHAP导出。

## 输出
Gaussian avatar PLY、FLAME mesh OBJ、animation/rotation MP4、motion replay目录与avatar.zip；代码也提供AR和Gaussian decoder训练产物。

## 流程
1. **身份拟合**：Pixel3DMM把肖像拟合到FLAME，得到身份几何、mask和三角绑定基础。
2. **点序列生成**：DINOv2与ShapeVAE编码肖像和点；decoder-only Transformer从固定BOS/均值点开始，自回归预测每个点的坐标与驱动它的FLAME三角形。
3. **高斯解码与动画**：Gaussian decoder融合点、三角绑定、AR特征和肖像特征，生成会随FLAME姿态/表情变形的高斯；回放驱动motion并输出MP4/PLY。
4. **训练分两阶段**：先准备并验证VHAP跟踪数据、训练AR几何模型，再导出AR特征和skin weights，最后训练Gaussian decoder。

## 关键机制
关键增量是将点的几何生成与FLAME三角绑定共同预测，再由decoder生成可动画高斯；因此同一身份生成后可换相机和表情，不需重复运行AR生成器。

## 结果证据
- 官方仓库提供本地preview-only、demo、motion replay、OBJ/PLY/MP4导出和AR/decoder训练脚本。（README Quick start/Training sections，https://github.com/KumapowerLIU/AvatarPointillist#quick-start）
- 公开source release candidate明确不含checkpoint、FLAME文件和训练录制。（README Assets and terms，https://github.com/KumapowerLIU/AvatarPointillist#assets-and-terms）

## 局限
- 没有checkpoint时，新身份端到端复现不能直接完成。
- 只覆盖头部，不解决全身、手、头发和服装。
- 需要Pixel3DMM、FLAME及其许可；未给出4090/M1 benchmark。

## 工程记录
- 先复现076_FREE preview和输出审计，再接自己的授权头像。
- 将identity image、mask、FLAME fit、motion和PLY分别记录hash。
- 与FlexAvatar/CAP4D比较同相机轨迹下的轮廓、嘴部、侧视和表情稳定性。

## 来源与阅读范围
- [AvatarPointillist官方仓库](https://github.com/KumapowerLIU/AvatarPointillist)
- [AvatarPointillist项目页/论文](https://arxiv.org/abs/2604.XXXXX)

逐段阅读官方仓库README的Quick start、Run one head、Method、Training、Assets and terms；未把论文摘要当作完整实验复现。

类型：capture；review_state：草稿；pending_revision：false
