# Google GNM Head Prediction：单图/视频到可驱动头部网格

- 类型：capture
- 审阅状态：草稿
- 待修订：false

## 问题
头部高斯工作流常把检测、初始化、视频身份一致性和驱动映射分散在多个工具，难以做可追溯的几何/表情复核。

## 输入
单张裁剪人脸或单目视频；Python 3.12+环境；GLR/GMR与JAX fitter模型权重。

## 输出
729点稠密标记、GNM参数化头部网格（含眼球、牙齿、舌头）、共享身份的视频拟合结果，以及OpenXR 68维表情权重。

## 流程
### GLR稠密标记
从图像预测729个脸部与口腔标记并给出不确定性，输出几何观测。

### GMR初始化
单次前向从裁剪RGB预测GNM身份、表情和相机空间姿态，作为拟合初值。

### JAX视频拟合
对整段视频优化共享身份，同时加入碰撞约束和时间平滑，输出稳定的身份/表情/头部姿态参数。

### OpenXR映射
将GNM表情和眼睛注视参数映射到68个OpenXR face-tracking权重，供现有头部驱动链路使用。

## 关键机制
GNM把身份、表情、头部姿态、眼球、牙齿和舌头放进解耦的参数化统计头部模型；Prediction用稠密标记和视频拟合约束同一身份。

## 结果与证据
- **官方页面提供GLR、GMR、JAX拟合、OpenXR转换和本地Quickstart。** 证据：GNM Prediction页面的Pipeline、Models和Quick Start段落。（[https://google.github.io/GNM/prediction/](https://google.github.io/GNM/prediction/))
- **GNM仓库采用Apache 2.0并定位为参数化人头生态。** 证据：官方README。（[https://github.com/google/GNM](https://github.com/google/GNM))

## 局限
- 头部参数化网格不是全身高斯，也没有头发、衣服和手部连续性。
- 官方页面标注技术报告仍在补充，未提供用户设备上的性能数据。
- 能否提升用户现有FlexAvatar/CAP4D要通过同角度RGB、轮廓和口腔遮挡对比验证。

## 工程备注
- 先作为几何/表情先验和独立复核，不直接替换高斯头。
- 把模型版本、输入裁剪、yaw分桶、视频身份漂移和OpenXR输出保存到实验收据。

## 原始来源
- [GNM Head Prediction 官方页面](https://google.github.io/GNM/prediction/)
- [GNM 官方仓库](https://github.com/google/GNM)
- [GNM Head 技术报告](https://arxiv.org/abs/2607.23687)

## 阅读范围
已读官方仓库README与Prediction页面；未独立运行模型或读取完整技术报告实验表。
