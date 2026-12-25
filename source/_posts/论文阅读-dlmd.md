---
title: "论文阅读｜Dual-Level Modality De-Biasing for RGB-T Tracking"
categories:
  - 视觉目标跟踪
tags:
  - RGBT
  - 模态融合
  - 知识蒸馏
description: "DMD 处理 RGB 预训练骨干偏向可见光的特征偏差，以及两模态在跟踪预测中产生的响应偏差。"
readmore: true
venue: "IEEE TIP 2025"
paper_url: "https://doi.org/10.1109/TIP.2025.3562077"
date: 2026-12-24 00:00:00
updated: 2026-12-24 00:00:00
abbrlink: "51debc2"
---

> 图表取自原论文，保留原文编号。

## 论文信息

**方法** · DMD

**作者** · Yufan Hu, Zekai Shao, Bin Fan, Hongmin Liu

**Venue** · IEEE TIP 2025

- [论文资源](https://doi.org/10.1109/TIP.2025.3562077)

DMD 处理 RGB 预训练骨干偏向可见光的特征偏差，以及两模态在跟踪预测中产生的响应偏差。

<!-- more -->

## 1. 研究动机

热红外的成像规律与可见光不同。用 RGB 数据预训练的骨干直接提取 TIR 特征，未必能保留温度相关线索。即使两个分支都能提取特征，它们对目标和干扰的位置响应也可能不一致。论文分别在表征和预测两处处理这类偏差。

## 2. 方法

![原文 Fig. 2 DMD 整体架构](/images/tracking/dlmd/fig2.png)

**Fig. 2。** 红外感知适配器 IA 改善预训练骨干对 TIR 的表征，跨融合适配器 CFA 负责传递互补信息。响应解耦蒸馏 RDD 在训练时利用教师响应约束预测，分别处理不同区域的定位证据。三个模块对应红外特征、双模态交互和预测响应，适合按这个顺序读图。

## 3. 主结果与消融

![原文 Table I 四套基准的比较](/images/tracking/dlmd/table1.png)

**Table I。** 原表按骨干与预训练来源比较 GTOT、RGBT210、RGBT234、LasHeR。使用 SOT 预训练配置时，LasHeR 为 72.6/68.6/57.6（PR/NPR/SR）。对照时要核对预训练来源，避免把骨干收益全归因于去偏模块。

![原文 Table IV LasHeR 组件消融](/images/tracking/dlmd/table4.png)

**Table IV。** 同一基线的 SR 为 47.8，单加 IA 为 53.9、单加 CFA 为 54.7、二者并用为 56.0；在此基础上加 RDD 后达到 57.6。这个对照支持特征级与响应级调整都有效，也显示各模块的增益不可直接相加。

![原文 Fig. 5 LasHeR 跟踪结果](/images/tracking/dlmd/fig5.png)

**Fig. 5。** 两段序列同时展示 RGB、TIR 和各方法的边界框。沿时间轴看偏离后是否持续漂移，并对照相应模态的可见性；单个示例无法判定哪一模块单独起作用。

## 4. 阅读结论

DMD 适合作为 RGB 预训练到双模态跟踪的去偏基线。复用表格结果时，应区分固定模板与在线更新模板，也要区分抢救弱模态和改善常规配对输入。
