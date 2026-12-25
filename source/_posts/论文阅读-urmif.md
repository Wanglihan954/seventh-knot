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
updated: 2026-12-25 15:06:00
abbrlink: "879cbd3"
---

**✨ 导读** · 融合输出为配准提供反馈。论文用真实错位数据检验这种约束能否抑制鬼影。

**作者** · Jinyuan Liu、Zengxi Zhang、Jiahao Zhang、Zhiying Jiang、Long Ma、Xin Fan、Risheng Liu

**单位** · 大连理工大学、东京大学、大连海事大学

**论文标题** · Universal Representation for Real-World Misaligned Infrared-Visible Image Fusion

[论文原文](https://doi.org/10.1109/TPAMI.2026.3720312) · [官方项目](https://github.com/ZengxiZhang/URMIF)

<!-- more -->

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

主导平面给出稳定的几何起点。多深度场景中的视差仍需要后续局部修正。「融合反过来约束配准」应从训练目标和模块交互理解，当前可访问摘要不足以确认推理迭代次数。

## 📊 基准与实验

![作者原图｜RIVIR 数据示例](/images/multimodal-papers/URMIF/dataset.png)

**作者原图｜RIVIR 数据示例** · 包含场景分布、跨环境与跨视角样例。

作者仓库列出 RIVIR 的公开数据为 1,300 对未对齐图像，使用 FLIR T1050sc 采集，RGB 为 1280×960，红外为 1024×768。论文摘要报告提供配准真值，并验证了融合及下游检测、分割。[官方代码与数据](https://github.com/ZengxiZhang/URMIF) · [论文摘要](https://pubmed.ncbi.nlm.nih.gov/42550754/)

现有图表来自作者公开仓库。主结果与消融表需对照正式 PDF。比较时应分开记录配准误差、融合质量和下游表现，三者会受不同因素影响。

## ✨ 总结与我的理解

最应检验的是闭环反馈是否真正改变了形变估计。可以在相同特征与形变模块下去掉反馈，按平面区域和深度突变区域分别评测。这样能区分收益来自稳定初始化，还是来自后续融合约束。
