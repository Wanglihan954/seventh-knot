---
title: "论文阅读｜URMIF：让融合结果反馈真实错位下的配准"
categories:
  - 多模态
tags:
  - 图像配准
  - 图像融合
  - 数据集
venue: "IEEE TPAMI 2026"
paper_url: "https://doi.org/10.1109/TPAMI.2026.3720312"
code_url: "https://github.com/ZengxiZhang/URMIF"
description: "融合输出为配准提供反馈。论文用真实错位数据检验这种约束能否抑制鬼影。"
readmore: true
mathjax: false
date: 2026-12-25 15:06:00
updated: 2026-12-25 19:45:44
abbrlink: "879cbd3"
---

**✨ 导读** · 融合输出为配准提供反馈。论文用真实错位数据检验这种约束能否抑制鬼影。

<!-- more -->

**作者** · Jinyuan Liu、Zengxi Zhang、Jiahao Zhang、Zhiying Jiang、Long Ma、Xin Fan、Risheng Liu

**单位** · 大连理工大学、东京大学、大连海事大学

**论文标题** · Universal Representation for Real-World Misaligned Infrared-Visible Image Fusion

[论文原文](https://doi.org/10.1109/TPAMI.2026.3720312) · [官方项目](https://github.com/ZengxiZhang/URMIF)

## 🔍 研究背景

串行配准与融合会把前一阶段的残余错位带到输出图中。URMIF 的重点是建立从融合回到形变估计的约束，并用不同的表征支持几何对齐和细节保留。

## 🔥 核心贡献

共享几何与模态纹理解耦、融合反馈约束配准、真实错位基准 RIVIR。

## 🛠️ 研究方法

![作者原图｜表征解耦与双向耦合框架](/images/multimodal-papers/URMIF/structure.png)

**作者原图｜表征解耦与双向耦合框架** · 先区分结构与纹理，再结合跨尺度形变和融合反馈。

| 设计 | 用途 |
| --- | --- |
| 模态同质表征 | 提取共享结构与语义，给跨模态几何匹配提供依据 |
| 模态异质表征 | 保留热显著性与可见纹理，给融合提供互补内容 |
| 双向耦合 | 粗到细估计形变，融合分支提供反馈正则 |
| 主导平面先验 | 用主要场景平面初始化全局与局部单应性，缓解不稳定匹配 |

### 从共享结构到局部形变

![原文表 I｜UMFR 编码与重建架构](/images/multimodal-papers/URMIF/paper-table-1.png)

**表 I** · 编码器逐级降采样，重建分支用残差块和两次上采样恢复分辨率。跨模态转换与重建监督共同约束这里的表征。

![原文图 3｜形变聚合与谱相关注意力](/images/multimodal-papers/URMIF/paper-fig-3.png)

**图 3** · SCA 用中心化后的光谱相关性建立跨位置联系。低分辨率阶段从匹配回归角点偏移，求全局单应性；高分辨率阶段再直接预测像素级残余形变。

![原文图 4｜双模态主导平面对比损失](/images/multimodal-papers/URMIF/paper-fig-4.png)

**图 4** · VDP 与 IDP 分别从可见光和红外侧约束主导平面。全局对齐先利用这些结构稳定的区域，多深度视差交给局部形变进一步修正。

![原文图 5｜模态异质融合网络](/images/multimodal-papers/URMIF/paper-fig-5.png)

**图 5** · 掩膜子空间注意力整合主导平面与模态特有特征，棋盘注意力随后建模通道和空间关系。实验按联合训练的条件理解融合反馈。

## 📊 基准与实验

![作者原图｜RIVIR 数据示例](/images/multimodal-papers/URMIF/dataset.png)

**作者原图｜RIVIR 数据示例** · 包含场景分布、跨环境与跨视角样例。

### RIVIR 与参考形变

RIVIR 共 1,300 对真实未对齐图像，由 FLIR T1050sc 采集。RGB 为 1280×960，红外为 1024×768，涵盖不同光照、视角、城市环境和重复结构。本文把 RIVIR 的真实错位与从已对齐图像合成的扰动分开评估。[官方代码与数据](https://github.com/ZengxiZhang/URMIF)

![原文图 7｜参考形变的人工构造流程](/images/multimodal-papers/URMIF/paper-fig-7.png)

**图 7** · 先均匀选取超过 10 对人工对应点，用 RANSAC 估计全局单应性，再给残余错位区域补局部对应并估计弹性位移。全局变换和局部位移组合为参考场。

### 配准主实验

![原文表 II｜四个数据集上的配准结果](/images/multimodal-papers/URMIF/paper-table-2.png)

**表 II** · FMB、Nirscene、Potsdam 上四项指标均领先。RIVIR 上 RMSE 为 28.56、NCC 为 0.80、MI 为 1.06，三项领先。SSIM 为 0.61，低于 NeMAR 的 0.67。

![原文图 8｜四个数据集上的配准定性比较](/images/multimodal-papers/URMIF/paper-fig-8.png)

**图 8** · 同时对照真值叠图和差值图。建筑边缘或灯具附近的橙蓝错边、差值图里的残留轮廓，都能提示哪些位置仍有偏移。

### FMB 融合质量

![原文图 9｜FMB 融合定性对照](/images/multimodal-papers/URMIF/paper-fig-9.png)

![原文图 10｜FMB 融合指标分布](/images/multimodal-papers/URMIF/paper-fig-10.png)

**图 9–10** · 放大框用于判断热显著目标和可见纹理能否同时保留。箱线图给出 SD、MI、CC、VIF 的样本分布。URMIF 的 MI 和 VIF 中位数最高，CC 和 SD 中位数次高，也可结合箱体宽度判断结果的一致性。

### 四组消融

#### 通用多模态表征

![原文图 11｜表征消融的定性对比](/images/multimodal-papers/URMIF/paper-fig-11.png)

![原文图 12｜表征消融的定量结果](/images/multimodal-papers/URMIF/paper-fig-12.png)

**图 11–12** · 比较无转换、单向转换和完整双向转换。定性图检查差值图是否残留明显结构，定量图看各组小提琴分布。在 RIVIR 上各组差距比部分合成错位基准更小。

#### 模态异质融合

![原文图 13｜融合模块消融的定性对比](/images/multimodal-papers/URMIF/paper-fig-13.png)

![原文图 14｜融合模块消融的定量结果](/images/multimodal-papers/URMIF/paper-fig-14.png)

**图 13–14** · 去掉主导平面、掩膜子空间注意力或棋盘注意力后，重点查看人物曝光和衣物细节。完整模型在四项融合指标上的中位数均最高。

#### 形变聚合与谱相关注意力

![原文图 15｜形变聚合的定性消融](/images/multimodal-papers/URMIF/paper-fig-15.png)

![原文图 16｜形变聚合的累计分布](/images/multimodal-papers/URMIF/paper-fig-16.png)

**图 15–16** · 用 GC、GQPR、Focus 作对照，观察局部对齐和跨样本指标分布。RMSE 越低越好，NCC、MI、SSIM 越高越好，解读曲线时应先确认指标方向。

#### 主导平面对比损失

![原文图 17｜主导平面损失的定性消融](/images/multimodal-papers/URMIF/paper-fig-17.png)

![原文图 18｜主导平面损失的定量消融](/images/multimodal-papers/URMIF/paper-fig-18.png)

**图 17–18** · 对照去掉可见光侧、红外侧和两侧约束的设置，检查建筑和道路边界的残余错位。完整模型的 RMSE 分布向较低值偏移，其余三项指标向较高值偏移。

### 下游感知

![原文图 19｜检测与语义分割结果](/images/multimodal-papers/URMIF/paper-fig-19.png)

**图 19** · 作者在 M3FD 检测和 FMB 分割上固定下游模型，分别用 TarDAL 与 SegMiF 对照不同配准输入。这组实验提供定性案例，可检查行人漏检和分割边界偏移，论文未列对应的总体检测或分割指标表。

## ✨ 总结与我的理解

最应检验的是闭环反馈是否真正改变了形变估计。可以在相同特征与形变模块下去掉反馈，按平面区域和深度突变区域分别评测。这样能区分收益来自稳定初始化，还是来自后续融合约束。
