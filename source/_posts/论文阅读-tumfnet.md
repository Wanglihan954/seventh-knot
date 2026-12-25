---
title: "论文阅读｜Template-based Uncertainty Multimodal Fusion Network for RGBT Tracking"
categories:
  - 视觉目标跟踪
tags:
  - RGBT
  - 不确定性
  - 模态融合
description: "TUMFNet 用模板与搜索区域的匹配证据估计两路可信度，并用首帧模板作为在线模板更新的质量参照。"
readmore: true
venue: "IJCAI 2025"
paper_url: "https://github.com/dongdong2061/IJCAI25-TUMFNet"
date: 2026-12-24 00:00:00
updated: 2026-12-24 00:00:00
abbrlink: "52a7ef4"
---

> 图表取自原论文，保留原文编号。

## 论文信息

**方法** · TUMFNet

**作者** · Zhaodong Ding, Chenglong Li, Shengqing Miao, Jin Tang

**Venue** · IJCAI 2025

- [论文资源](https://github.com/dongdong2061/IJCAI25-TUMFNet)

TUMFNet 用模板与搜索区域的匹配证据估计两路可信度，并用首帧模板作为在线模板更新的质量参照。

<!-- more -->

## 1. 研究动机

同一段视频里，光照、热交叉和遮挡都会改变哪一路更可信。模板更新又会反过来影响未来的质量估计。如果候选模板被遮挡或含有干扰，一次误更新可能放大后续漂移。

## 2. 方法

![原文 Fig. 1 整体架构](/images/tracking/tumfnet/fig1.png)

**Fig. 1。** UMFM 根据模板与搜索区域之间的匹配构造证据，通过主观逻辑估计 RGB、TIR 的不确定性，再调整融合权重。CTUM 比较候选与初始模板质量，周期性决定是否替换动态模板。融合面对的是当前观测质量，更新面对的是未来用于匹配的参考是否可靠。

## 3. 实验

![原文 Table 1 四套基准主对比](/images/tracking/tumfnet/table1.png)

**Table 1。** GTOT 的 PR/SR 为 95.5/80.2，RGBT234 的 MPR/MSR 为 90.8/67.8，LasHeR 的 PR/NPR/SR 为 76.4/72.7/61.4，原表报告 41 FPS。此处是标准配对基准，结果对应模态质量起伏下的常规跟踪。

![原文 Table 2 模块消融](/images/tracking/tumfnet/table2.png)

**Table 2。** LasHeR SR 从 56.7 增至加入 UMFM 后的 58.9，再加 CTUM 后达到 61.4。由于表中未单独给出 CTUM 一项，2.5 个百分点只对应已启用 UMFM 的配置。

![原文 Fig. 4 代表性序列](/images/tracking/tumfnet/fig4.png)

**Fig. 4。** 上、下图可对照两种成像中目标线索的强弱，并检查预测框是否围住同一目标。结果与组件消融一起读，可以分别理解序列现象与平均收益。

## 4. 阅读结论

这篇可以和 UATrack 对读。TUMFNet 已包含证据融合和对比模板更新，UATrack 进一步引入模板状态的高斯表征增强。阅读本篇时先弄清两种不确定性使用位置，便于定位期刊扩展具体增加了什么。
