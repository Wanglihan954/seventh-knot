---
title: "论文阅读｜IAMTrack: Interframe Appearance and Modality Tokens Propagation with Temporal Modeling for RGBT Tracking"
categories:
  - 视觉目标跟踪
tags:
  - RGBT
  - 时序建模
  - 模态融合
description: "IAMTrack 用模态 token 和外观 token 把不同类型的线索沿视频传播，再用时序关系建模补充历史上下文。"
readmore: true
mathjax: false
venue: "Applied Intelligence 2025"
paper_url: "https://doi.org/10.1007/s10489-025-06438-w"
date: 2026-12-24 00:00:00
updated: 2026-12-24 00:00:00
abbrlink: "f479a61"
---

> 图表取自原论文，保留原文编号。

## 论文信息

**作者** · Huiwei Shi, Xiaodong Mu, Hao He, Chengliang Zhong, Bo Zhang, Peng Zhao

**方法** · IAMTrack

- [论文出版页](https://doi.org/10.1007/s10489-025-06438-w)

IAMTrack 用模态 token 和外观 token 把不同类型的线索沿视频传播，再用时序关系建模补充历史上下文。

<!-- more -->

## 1. 研究动机

同一目标的外观与位置会变，两种传感器的有效信息也在变。反复从固定模板做逐帧匹配难以吸收这些变化。IAMTrack 为模态质量和目标外观分别维护紧凑状态，使后续帧能够利用先前观测。

## 2. 方法

![原文 Fig. 2 IAMTrack 总体架构](/images/tracking/iamtrack/fig2.png)

**Fig. 2。** 双路模板和搜索帧进入融合编码器，时序自适应 token 在相邻帧间传递。模态 token 汇总判别性较强的区域及可能的目标位置，外观 token 则捕获目标形态变化。训练使用多帧片段来学习过去状态和当前预测之间的关系。

![原文 Fig. 4 自适应 token 在编码器中的使用](/images/tracking/iamtrack/fig4.png)

**Fig. 4。** 对照两种编码层，观察模态特征如何混合、外观和位置线索如何进入注意力。传播的是压缩后的 token，推理时不需要重新运行整段历史视频。

## 3. 实验

![原文 Table 1 主对比](/images/tracking/iamtrack/table1.png)

| 数据集 | 原文结果 | 指标顺序 |
| --- | --- | --- |
| VTUAV 短时 | 83.3 / 71.8 | MPR / MSR |
| VTUAV 长时 | 60.8 / 53.6 | MPR / MSR |
| LasHeR | 69.5 / 65.2 / 56.1 | PR / NPR / SR |
| RGBT234 | 86.7 / 64.0 | MPR / MSR |

**Table 1。** 论文报告 15.1 FPS。VTUAV 短时和长时条目应分别对照，长时包含目标更容易离开可搜索区域的情形。

![原文 Table 4 跨帧 token 传播消融](/images/tracking/iamtrack/table4.png)

**Table 4。** VTUAV 长时 MSR 从 baseline 的 45.8 到无传播 token 的 47.0，加入模态 token 达到 51.1，完整模型为 53.6。结合各配置逐项变化，可以把训练与传播机制的收益分开看。

![原文 Fig. 9 VTUAV 长时定性结果](/images/tracking/iamtrack/fig9.png)

**Fig. 9。** 多条序列并列展示遮挡、光照变化和变形等场景。定性图支持比较短段内是否持续跟住，同一帧的正确预测不足以证明长时重定位能力。论文也提到目标离开视野后重新定位仍是限制。

## 4. 阅读结论

可以和同一研究组的 [RecheckTrack](/posts/c19ea42/) 对读。IAMTrack 主要研究表征和跨帧 token 传播，RecheckTrack 进一步用回溯验证筛选候选、扩大搜索范围。两者在 VTUAV 长时的差异可用来提出关于恢复能力的假设，定量归因还需要控制消融条件。
