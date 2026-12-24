---
title: "论文阅读｜Cross-modulated Attention Transformer for RGBT Tracking"
categories:
  - 视觉目标跟踪
tags:
  - RGBT
  - 模态融合
  - Transformer
description: "CAFormer 先在两路分别计算相关性，再让两个模态互相调制相关图，以改善弱模态带来的错误匹配。"
readmore: true
mathjax: false
venue: "AAAI 2025"
paper_url: "https://doi.org/10.1609/aaai.v39i8.32938"
date: 2026-12-24 00:00:00
updated: 2026-12-24 00:00:00
abbrlink: "e912cb7"
---

> 图表取自原论文，保留原文编号。

## 论文信息

**作者** · Yun Xiao, Jiacong Zhao, Andong Lu, Chenglong Li, Bing Yin, Yin Lin, Cong Liu

**方法** · CAFormer

- [论文出版页](https://doi.org/10.1609/aaai.v39i8.32938)

CAFormer 先在两路分别计算相关性，再让两个模态互相调制相关图，以改善弱模态带来的错误匹配。

<!-- more -->

## 1. 研究动机

当 RGB 在低照度下细节不足，或热红外中有相似干扰目标时，模板和搜索区域的注意力分数可能在两个模态间冲突。作者选择在注意力权重形成的阶段交换信息，从源头修改定位所依赖的相关性。

## 2. 方法

![原文 Fig. 3 CAFormer 总体架构](/images/tracking/cmat/fig3.png)

**Fig. 3。** 每路输入包含模板和搜索 token，由普通 Transformer block 和 CAFormer block 编码。两路通过相关性调制交互，最后将搜索区域表征交给跟踪头。候选 token 消除与相关性增强都在原文中有独立消融。

![原文 Fig. 4 跨模态相关性调制 CME](/images/tracking/cmat/fig4.png)

**Fig. 4。** 每一路先由自身 query、key 构造相关图。CME 对所选区域交换与修正两路相关分数，再用于注意力聚合。模板与搜索之间的匹配、搜索区域内部关系可以分别讨论，原文按矩阵块检验其贡献。

## 3. 实验

![原文 Table 1 五套基准对比](/images/tracking/cmat/table1.png)

**Table 1。** CAFormer 在 RGBT234 为 88.3/66.4（PR/SR），LasHeR 为 70.0/66.1/55.6（PR/NPR/SR），VTUAV 为 88.6/76.2（PR/SR），原表报告 83.6 FPS。不同论文的速度受硬件、输入和实现影响。

![原文 Table 3 调制相关图的区域消融](/images/tracking/cmat/table3.png)

**Table 3。** 单独调制 ST 在 RGBT234 上达到 66.4 SR，调制 SS 为 65.8，TS 为 65.7。将 ST 和 SS 作为一个整体处理得到 64.4 SR。这个对照支持按匹配关系选择调制区域。

![原文 Fig. 2 定性对比](/images/tracking/cmat/fig2.png)

**Fig. 2。** 同一输入对比 TBSI、去掉 CME 的自注意力及完整模型。定位响应图是跟踪头输出，可以看峰值是否落在 GT 附近、相似干扰处是否仍有强峰。

![原文 Fig. 5 RGBT234 挑战属性表现](/images/tracking/cmat/fig5.png)

**Fig. 5。** 每个轴对应一个属性，括号显示该轴的最小与最大成功率。可靠的读法是沿同一条轴对照各模型。

## 4. 阅读结论

CAFormer 适合作为相关图层融合基线。在对齐数据上改善相关性，与对空间失准或模态缺帧建立独立机制是不同问题，后两者需要单独协议验证。
