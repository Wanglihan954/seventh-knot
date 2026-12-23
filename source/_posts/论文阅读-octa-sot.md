---
title: "论文阅读｜OCTA-SOT: Online Cross-Modal Trajectory Adjustment for RGBT Anti-UAV Single Object Tracking under Spatio-Temporal Misalignment"
categories:
  - 视觉目标跟踪
tags:
  - RGBT
  - 未配准
  - 时序建模
description: "OCTA-SOT 研究可见光和热红外视频同时出现空间偏差与时间不同步时的单目标跟踪。它在两个现成单模态跟踪器输出的轨迹上做在线修正，实验衡量了误差修正和低质量观测互补所带来的收益。"
readmore: true
mathjax: false
venue: "Springer 2026"
paper_url: "https://doi.org/10.1007/978-3-032-37335-9_17"
date: 2026-12-24 00:00:00
updated: 2026-12-24 00:00:00
abbrlink: "a45c9e1"
---

> 图表取自原论文，保留原文编号。

## 论文信息

**作者** · Xiaokang Liu, Qi Jia, Jinrui Wang, Chengzhou Li, Yu Liu, Weimin Wang

**Venue** · Springer 2026

- [论文出版页](https://doi.org/10.1007/978-3-032-37335-9_17)

OCTA-SOT 研究可见光和热红外视频同时出现空间偏差与时间不同步时的单目标跟踪。它在两个现成单模态跟踪器输出的轨迹上做在线修正，实验衡量了误差修正和低质量观测互补所带来的收益。

<!-- more -->

## 1. 研究动机

空间失准意味着同一目标在两种传感器里可能偏离不同的位置，时间失准意味着同一索引的两帧可能记录了目标在不同时刻的状态。两种因素叠加时，直接借用另一路的位置可能增加误差。作者把问题写成观测与状态之间的关系，重点考察跨模态轨迹能否提供纠错线索。

## 2. 核心贡献

- 将时空失准定义为 RGB 与 TIR 轨迹之间的关联问题。
- 在单模态跟踪输出之上做在线联合修正，保持底层跟踪器可替换。
- 分别观察镜头运动补偿、跨模态修正及二者叠加的作用。

## 3. 方法

![原文 Fig. 2 整体架构](/images/tracking/octa-sot/fig2.png)

**Fig. 2。** 左侧两路独立产生跟踪观测。右侧循环利用可信观测修正跨模态映射及低置信观测，并将结果带入后续状态。它与 AMNet、PMATrack 一类先对齐图像特征再融合的工作形成互补，比较时要区分对齐发生在特征层还是轨迹层。

## 4. 实验

![原文 Table 1 主对比](/images/tracking/octa-sot/table1.png)

| 方法 | 双模态平均 AUC | 平均 Precision | 平均 Normalized Precision |
| --- | ---: | ---: | ---: |
| DiMP | 62.95 | 82.05 | 79.80 |
| SiamDT | 71.45 | 94.63 | 91.42 |
| OCTA-SOT（手工配置） | 72.23 | 94.96 | 91.68 |

**Table 1。** 以 DiMP 为底座的前后对照能直接读出后处理收益。表中 Mean 是 RGB 与 TIR 两路指标的平均，不能与只评一侧的指标等同。以原表四舍五入的数值计算，AUC 增加 9.28 个百分点。

![原文 Fig. 3 成功率与归一化精度曲线](/images/tracking/octa-sot/fig3.png)

**Fig. 3。** 上排对应 RGB，下排对应 TIR。成功率曲线衡量不同重叠阈值下的表现，归一化精度曲线关注中心误差。两者一起看，能区分中心更准与整个框重叠更好的情况。

![原文 Table 2 消融](/images/tracking/octa-sot/table2.png)

**Table 2。** 平均 AUC 从 62.95 上升至 67.57（仅镜头运动估计）或 69.09（仅手工配置的联合修正）；二者叠加达到 72.23。消融支持两个环节互补，幅度仍应放在该数据集与底座内解释。

![原文 Fig. 4 昼夜定性对照](/images/tracking/octa-sot/fig4.png)

**Fig. 4。** 昼夜两例把可见光与红外的框放在相同行列，可检查哪一路先发生漂移。案例支撑机制解读，跨场景稳定性以整体曲线为准。

## 5. 阅读结论

这篇可以放在未配准 RGBT 的轨迹层方法一组。Anti-UAV300 上的实验能说明跨模态修正在该协议内有效，跨数据集和双路同时弱观测时的表现需要额外验证。
