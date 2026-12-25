---
title: "论文阅读｜PURA: Parameter Update-Recovery Test-Time Adaption for RGB-T Tracking"
categories:
  - 视觉目标跟踪
tags:
  - RGBT
  - 测试时适配
  - 域偏移
description: "PURA 在测试时根据无标签样本统计快速更新，并用参数分解恢复部分更新方向，以减轻持续适配后的知识遗忘。"
readmore: true
venue: "CVPR 2025"
paper_url: "https://melantech.github.io/PURA/"
date: 2026-12-24 00:00:00
updated: 2026-12-24 00:00:00
abbrlink: "53ac0d6"
---

> 图表取自原论文，保留原文编号。

## 论文信息

**方法** · PURA

**作者** · Zekai Shao, Yufan Hu, Bin Fan, Hongmin Liu

**Venue** · CVPR 2025

- [论文资源](https://melantech.github.io/PURA/)

PURA 在测试时根据无标签样本统计快速更新，并用参数分解恢复部分更新方向，以减轻持续适配后的知识遗忘。

<!-- more -->

## 1. 研究动机

训练集与部署场景的光照、背景或传感器分布可能不同。固定参数难以随环境变化，逐帧反向传播有明显成本，连续更新也可能把模型推离有效的预训练状态。PURA 把适配分成快速更新与受控恢复。

## 2. 方法

![原文 Fig. 2 PURA 更新与恢复框架](/images/tracking/pura/fig2.png)

**Fig. 2。** FPU 用测试特征的统计信息更新归一化相关参数，无须反向传播。PDR 对参数变化做正交分解，识别主要更新方向，并沿相关方向逐步恢复。动量调节使用分解信息反馈更新强度。这里更新的是模型参数，和只替换目标模板的在线策略作用对象不同。

## 3. 实验

![原文 Table 3 三种跨数据集适配场景](/images/tracking/pura/table3.png)

**Table 3。** LasHeR→RGBT234 时，无适配为 90.8/67.6（MPR/MSR），PURA 为 93.3/70.3。无适配为 59.5 FPS，PURA 为 42.0 FPS。LasHeR→GTOT 上 Tent 的指标略高，PURA 更快。这个对照应同时看精度与额外开销。

![原文 Table 5 组件消融](/images/tracking/pura/table5.png)

**Table 5。** LasHeR→RGBT234 的 MSR 随组件加入从 67.6 到 69.2、69.6、70.3。表格提供的是累加对照，可以分别检查快速更新后的恢复与动量调节带来的增量。

![原文 Fig. 3 挑战属性比较](/images/tracking/pura/fig3.png)

**Fig. 3。** 两张雷达图分别看精度和成功率。比较时固定同一个属性轴，检查适配收益是否集中在遮挡、低照或快速运动等条件。

## 4. 阅读结论

PURA 适合放在跨域部署这一条线上。若要检验它在视频内反复变化的环境中的作用，需要记录场景切换时间、恢复速度以及序列之间如何重置参数。
