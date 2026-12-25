---
title: "论文阅读｜GenRF：生成式先验驱动的无预配准图像融合"
categories:
  - 多模态
tags:
  - 图像融合
  - 未配准
  - 生成模型
venue: "arXiv 2026"
paper_url: "https://arxiv.org/abs/2611.24157"
description: "在真实错位和成像退化同时发生时，GenRF 用生成模型直接输出融合图，以可见光为几何参考。"
readmore: true
mathjax: false
date: 2026-12-25 15:06:00
updated: 2026-12-25 15:06:00
abbrlink: "83e6b17"
---

**✨ 导读** · 在真实错位和成像退化同时发生时，GenRF 用生成模型直接输出融合图，以可见光为几何参考。

**作者** · Linfeng Tang、Zhijun Fan、Yang Chen、Zizhuo Li、Hao Zhang、Jiayi Ma

**单位** · 武汉大学、睿创微纳

**论文标题** · GenRF: Generative Registration-free Image Fusion

[论文原文](https://arxiv.org/abs/2611.24157) · [官方项目](https://linfeng-tang.github.io/GenRF/)

<!-- more -->

## 🔍 研究背景

不同深度的视差、部分视场重叠和输入退化可能同时存在。对齐、复原、融合分开执行时，误差会跨阶段传递。GenRF 把错位且退化的观测直接作为条件，生成以可见光几何为参考的融合图。

## 🔥 核心贡献

用生成先验处理退化、跨位置检索互补线索，并用联合扰动训练检验真实错位的泛化。

## 🛠️ 研究方法

![图 2｜框架与在线扰动](/images/multimodal-papers/GenRF/fig2.png)

**图 2｜框架与在线扰动** · 读图时分别追踪参考流、噪声流和训练扰动。

![图 3｜红外注意力响应](/images/multimodal-papers/GenRF/fig3.png)

**图 3｜红外注意力响应** · 峰值说明哪些位置被关注，不能直接当作标定或像素级配准真值。

- **条件生成。** 对预训练 FLUX 做 LoRA 适配，以可见光、红外与文本指令作为条件。
- **潜空间的跨位置检索。** 参考图像 token 参与注意力，允许可见光查询匹配不同坐标的红外证据。原文 Fig. 3 展示对应峰值，模型本身未输出可单独评测的稠密形变场。
- **在线扰动。** 在训练中改变红外几何，并对观测构造退化。前者让模型学习跨位置取证，后者让模型学习去除输入噪声或外观退化。

[作者项目页的框架、定性结果和实验表](https://linfeng-tang.github.io/GenRF/)

## 📊 基准与实验

![表 1｜真实错位融合](/images/multimodal-papers/GenRF/table1.png)

**表 1｜真实错位融合** · 保留全部基线，DVTOD 的 EN 存在更高的对照。

![图 4｜真实错位定性对比](/images/multimodal-papers/GenRF/fig4.png)

**图 4｜真实错位定性对比** · 放大看边缘与小目标，避免只看整体亮度。

![表 2｜MSRS、LLVIP 与 M3FD](/images/multimodal-papers/GenRF/table2.png)

**表 2｜MSRS、LLVIP 与 M3FD** · 读各数据集对应的完整列组。

![表 3｜DVTOD 目标检测](/images/multimodal-papers/GenRF/table3.png)

**表 3｜DVTOD 目标检测** · 检测框采用可见光参考坐标。

![表 S1｜训练退化设置](/images/multimodal-papers/GenRF/tableS1.png)

**表 S1｜训练退化设置** · 记录每个扰动的参数范围，避免用未经核对的退化模拟替代。

![表 S2｜效率](/images/multimodal-papers/GenRF/tableS2.png)

**表 S2｜效率** · 原表规定了 640×480 输入，部分方法的完整耗时另含预配准。

| 数据 | EN ↑ | DeQA ↑ | LIQE ↑ | QualiCLIP ↑ |
| --- | ---: | ---: | ---: | ---: |
| Real Scene | 7.284 | 3.213 | 3.206 | 0.708 |
| DVTOD | 7.273 | 3.349 | 3.229 | 0.697 |

Real Scene 包含 250 对多设备实拍，DVTOD 为公开真实错位基准。DVTOD 的 EN 并非表内最高。检测按可见光参考坐标重新标注，比较时要保持几何标注与融合图一致。项目页的多曝光和多聚焦示例使用同一权重，属于零样本定性迁移证据。

## 🧪 消融实验

![图 7｜训练扰动定性消融](/images/multimodal-papers/GenRF/fig7.png)

**图 7｜训练扰动定性消融** · 分开看几何重影和复原残留。

![图 8｜训练扰动定量消融](/images/multimodal-papers/GenRF/fig8.png)

**图 8｜训练扰动定量消融** · 比较各版本的四种融合质量指标。

## ✨ 总结与我的理解

GenRF 可以作为无显式形变场路线的对照，但观感好和传感器细节可信仍需分别验证。复现时可把重叠区、仅一路可见区域分开打分，并检查温度结构、假边缘和生成内容对检测器的影响。
