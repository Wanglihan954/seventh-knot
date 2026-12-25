---
title: "论文阅读｜UniRTL：面向低照度的多模态跟踪基准"
categories:
  - 视觉目标跟踪
tags:
  - RGBT
  - 数据集
  - 低照度
venue: "Pattern Recognition 2025"
paper_url: "https://doi.org/10.1016/j.patcog.2024.110984"
description: "UniRTL 同时覆盖单目标和多目标跟踪，将场景照度纳入评测，并引入低照度相机作为第三路观测。"
readmore: true
date: 2026-12-25 12:00:00
updated: 2026-12-25 12:00:00
abbrlink: "61bc7a4"
---

> 图表取自原论文，保留原文编号。

UniRTL 同时覆盖单目标和多目标跟踪，将场景照度纳入评测，并引入低照度相机作为第三路观测。

[论文出版页](https://doi.org/10.1016/j.patcog.2024.110984)

<!-- more -->

## 1. 构建动机与数据组成

常见 RGBT 基准主要评价 SOT。低照度场景往往以挑战属性出现，难以单独比较不同照度下的表现。UniRTL 用实测照度划分低、中、高三个组，在同一平台采集 RGB、TIR 和低照度图像（L2），同时提供 SOT 与 MOT 数据。

![原文 Fig. 2 采集装置和配准](/images/tracking/unirtl/fig2.png)

先看采集几何与视场关系，再看配准前后。论文为三路数据构建空间对应关系。L2 是单独的成像来源，因此复现时要明确是 RGB+TIR 双路还是加上 L2。

![原文 Table 1 数据集对照](/images/tracking/unirtl/table1.png)

| 子集 | 同步场景数 | 各场景的观测 |
| --- | ---: | --- |
| SOT | 626 | RGB、TIR、L2 |
| MOT | 50 | RGB、TIR、L2 |

合计 676 组视频，超过 158K 个同步帧三元组。原表的 474,288 按三路图像计数，与帧三元组的统计单位不同。

## 2. Unismot 基线

![原文 Fig. 5 Unismot 架构](/images/tracking/unirtl/fig5.png)

检测器生成候选与表征，数据关联模块维护轨迹。SOT 用首帧目标先验 FTP 约束要跟踪的实例，MOT 需要同时维护多个对象的身份。长时 SOT 引入 Re-ID 匹配找回离开搜索区的对象，MOT 利用低分检测减少轨迹断裂。

## 3. 实验

![原文 Table 6 照度分组的 SOT 对比](/images/tracking/unirtl/table6.png)

同一列组内比较 NPR、PR、SR，再观察同一模型跨照度的变化。照度分组还可能伴随场景与对象分布变化，分数差没有直接隔离照度的因果影响。原文 Table 11 和 Table 12 进一步比较单双三路配置与照度的交互。

![原文 Fig. 13 代表性跟踪结果](/images/tracking/unirtl/fig13.png)

沿时间轴查看多个预测框与真值的关系。遮挡后能否找回同一个目标，应和普通连续帧的定位表现分别判断。

## 4. 阅读结论

UniRTL 的特色是实测照度、第三路传感器和双任务协议。与 LasHeR 或 MV-RGBT 比较时，应该列明是否加入 L2、是否配准，以及具体使用哪个子集和指标。
