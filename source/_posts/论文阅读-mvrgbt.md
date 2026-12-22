---
title: "论文阅读｜Revisiting RGBT Tracking Benchmarks From the Perspective of Modality Validity: A New Benchmark, Problem, and Solution"
categories:
  - 视觉目标跟踪
tags:
  - "RGBT"
  - "模态失效"
  - "数据集"
description: "基于真实成像退化采集 MV-RGBT，并提出 MoETrack 在 RGB、TIR 与融合预测之间选择。"
readmore: true
mathjax: false
venue: "IEEE Transactions on Image Processing 2025"
paper_url: "https://doi.org/10.1109/TIP.2025.3611687"
code_url: "https://github.com/Zhangyong-Tang/MVRGBT"
date: 2026-12-23 00:00:00
updated: 2026-12-23 00:00:00
abbrlink: "6d1efa8"
---

> 图表取自原论文。原文编号保留在各图表旁。

## 论文信息

**作者** · Zhangyong Tang, Tianyang Xu, Xiao-Jun Wu, Xuefeng Zhu, Chunyang Cheng, Zhenhua Feng, Josef Kittler

**Venue** · IEEE Transactions on Image Processing 2025

- [论文出版页](https://doi.org/10.1109/TIP.2025.3611687)
- [作者代码与结果](https://github.com/Zhangyong-Tang/MVRGBT)

基于真实成像退化采集 MV-RGBT，并提出 MoETrack 在 RGB、TIR 与融合预测之间选择。

<!-- more -->

## 1. Motivation

传统 RGBT 基准多在两路都具备可用信息的场景采集。遇到浓雾、过曝等情况，RGB 还在输出图像，却可能看不清目标。TIR 也可能因为玻璃阻断热辐射、热反射或热背景杂波而失去定位信息。MV-RGBT 用真实采集考察**模态是否有效**以及**何时融合**。

## 2. Benchmark

![原文 Fig. 2 类别、场景与配准](/images/tracking/mvrgbt/fig2.png)

**Fig. 2。** 环形图给出对象、场景构成，右侧示例展示关键点配准。采集平台搭载 FLIR BOSON Plus 640 热红外传感器与 Intel RealSense D456 RGB 相机；作者在采集前用物理成因界定多模态必要场景，再拍摄符合条件的视频。LabelMe 生成粗标注后由研究者调整，框围住可见区域，完全不可见或完全遮挡时框值置零。

| 项目 | 组成与解释 |
| --- | --- |
| 规模 | 122 个视频，平均 737 帧，36 个目标类别，19 类场景 |
| MV-RGBT-RGB | RGB 主导，TIR 受热截断等影响 |
| MV-RGBT-TIR | TIR 主导，RGB 受极端光照或天气等影响 |
| 与缺失派生集的差别 | 真实失效帧仍有像素，可靠性需要由模型判断 |
| 与未配准协议的差别 | 原文执行关键点配准，主测的是模态有效性 |

## 3. Method

![原文 Fig. 4 MoETrack 框架](/images/tracking/mvrgbt/fig4.png)

**Fig. 4。** RGB、TIR 与 RGBT 三个专家分别输出预测，基于 ViT-B-256，并通过多专家梯度联合优化共享编码器。推理时，切换器依据评估得到的可靠性选择预测。选双路专家表示当前融合决策更合适，选单路专家表示该路的独立预测更可靠。

## 4. 实验

![原文 Fig. 7 总体及有效模态子集](/images/tracking/mvrgbt/fig7.png)

**Fig. 7。** 总体曲线看综合效果，按有效模态拆分后看方法究竟在哪一路失效时获益。原文 Table II 列出专家对照，在 MV-RGBT-TIR 上，RGB 专家的 SR 为 0.131，TIR 专家为 0.457，说明整体结果会掩盖明显的单路有效性差异。

![原文 Table II 单路与双路分析](/images/tracking/mvrgbt/table2.png)

**Table II。** 读同一跟踪器的 RGB、TIR、RGBT 三种输出，能区分单路证据质量与融合本身的收益。

![原文 Table III 常用基准对比](/images/tracking/mvrgbt/table3.png)

**Table III。** GTOT、RGBT234 和 LasHeR 对照用于检查新策略在常规基准上的表现。新基准的主要结论仍应结合 Fig. 7 和子集结果解释。

![原文 Table IV 模态专家消融](/images/tracking/mvrgbt/table4.png)

**Table IV。** 对比单专家训练的 SETrack、三专家共同训练后仅使用 RGBT 分支，以及完整 MoETrack，可以拆开共同训练和推理切换的贡献。原文报告完整模型相对 SETrack 在 MV-RGBT 上提升 2.9 个百分点 PR 和 1.7 个百分点 SR。

![原文 Fig. 9 模态失效场景可视化](/images/tracking/mvrgbt/fig9.png)

**Fig. 9。** 结合热红外截断和极端照明两类样例，看单路专家和融合专家分别何时发生漂移。

## 5. 阅读结论

MV-RGBT 适合评估“帧在，但不能信”的情形。研究模态失效时，可以分别报告两种有效模态子集，避免整体平均结果隐藏模型只依赖一路的问题。

## 相关笔记

- [UATrack](/posts/4f819ac/)
- [IPL](/posts/8e41fa2/)
