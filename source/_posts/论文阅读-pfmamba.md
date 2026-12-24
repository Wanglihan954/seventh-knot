---
title: "论文阅读｜RGBT Tracking via All-layer Multimodal Interactions with Progressive Fusion Mamba"
categories:
  - 视觉目标跟踪
tags:
  - RGBT
  - Mamba
  - 模态融合
description: "AINet 在每个编码层先做双模态交互，再集中融合各层结果。两级设计分别处理模态差异和跨深度的信息互补。"
readmore: true
mathjax: false
venue: "AAAI 2025"
paper_url: "https://doi.org/10.1609/aaai.v39i6.32618"
date: 2026-12-24 00:00:00
updated: 2026-12-24 00:00:00
abbrlink: "d5629a4"
---

> 图表取自原论文，保留原文编号。

## 论文信息

**作者** · Andong Lu, Wanyu Wang, Chenglong Li, Jin Tang, Bin Luo

**方法** · AINet

- [论文出版页](https://doi.org/10.1609/aaai.v39i6.32618)

AINet 在每个编码层先做双模态交互，再集中融合各层结果。两级设计分别处理模态差异和跨深度的信息互补。

<!-- more -->

## 1. 研究动机

低层纹理和高层语义各有用处。只在少数层融合容易丢掉早期线索，直接把所有层送进全局注意力又会增加显存开销。AINet 将层内交互和跨层交互拆开处理，原文的跨层序列涉及 3840 个 token。

## 2. 方法

![原文 Fig. 2 AINet 整体架构及 DFM、OFM](/images/tracking/pfmamba/fig2.png)

**Fig. 2。** RGB 和 TIR 分支由 ViT 编码。每个选定层的 **DFM** 用模态差异强化互补信息，并把增强后的表征送回骨干，同时额外旁路收集该层的融合特征。**OFM** 再按照经调整的顺序扫描收集到的多层序列，跟踪头使用其输出。DFM 回答同一层如何交换信息，OFM 回答不同层如何保留与聚合信息。差异也可能来自噪声，仍要结合跟踪指标检验它是否有利于定位。

## 3. 实验

![原文 Table 1 主对比](/images/tracking/pfmamba/table1.png)

**Table 1。** 384 分辨率下，LasHeR 为 74.2/70.1/59.1（PR/NPR/SR），VTUAV 为 88.0/75.3（PR/SR），速度为 37.5 FPS。对照 256 配置时同时看分辨率和 FPS，避免把输入变大带来的收益归给融合设计。

![原文 Table 2 模块消融](/images/tracking/pfmamba/table2.png)

**Table 2。** 固定 256 输入后，LasHeR 的 SR 从 56.9 升至仅 DFM 的 57.4、仅 OFM 的 57.3，以及两者启用后的 58.2。保留两模块但关掉顺序动态扫描时为 57.8；因此扫描顺序的增量应读作 0.4 个百分点。

![原文 Fig. 3 不同融合层数的特征可视化](/images/tracking/pfmamba/fig3.png)

**Fig. 3。** 并列比较 1、3、6、12 层融合输出，观察目标响应是否更集中、干扰是否减弱。论文 Table 3 的独立层数消融给出 56.9→57.4→57.8→58.2 的 SR 变化，可用来交叉验证热图的读法。

## 4. 阅读结论

AINet 的主要比较对象是同一帧不同层的融合。与 [MambaVT](/posts/b36f27d/) 并读时，可把前者视为跨层设计，后者视为跨帧模板与运动设计。实验仍要比较实际显存及吞吐，因为 ViT 骨干也会影响整网成本。
