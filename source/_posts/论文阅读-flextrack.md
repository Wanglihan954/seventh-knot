---
title: "论文阅读｜What You Have is What You Track: Adaptive and Robust Multimodal Tracking"
categories:
  - 视觉目标跟踪
tags:
  - "多模态跟踪"
  - "缺失模态"
  - "混合专家"
description: "用片段级异构专家和视频级遮蔽，适应热红外、深度和事件等辅助模态间歇缺失。"
readmore: true
mathjax: false
venue: "ICCV 2025"
paper_url: "https://openaccess.thecvf.com/content/ICCV2025/html/Tan_What_You_Have_is_What_You_Track_Adaptive_and_Robust_ICCV_2025_paper.html"
date: 2026-12-23 00:00:00
updated: 2026-12-23 00:00:00
abbrlink: "77c2e31"
---

> 图表取自原论文。原文编号保留在各图表旁。

## 论文信息

**作者** · Yuedong Tan, Jiawei Shao, Eduard Zamfir, Ruanjun Li, Zhaochong An, Chao Ma, Danda Paudel, Luc Van Gool, Radu Timofte, Zongwei Wu

**Venue** · ICCV 2025

- [论文出版页](https://openaccess.thecvf.com/content/ICCV2025/html/Tan_What_You_Have_is_What_You_Track_Adaptive_and_Robust_ICCV_2025_paper.html)

用片段级异构专家和视频级遮蔽，适应热红外、深度和事件等辅助模态间歇缺失。

<!-- more -->

## 1. Motivation

实际录制时传感器的帧时间和曝光时长不同，额外模态可能在一段视频中间断出现。传统双路跟踪器往往假设两路连续可用，测试时碰到模态组合随帧变化就容易退化。FlexTrack 把重点放在按现有信息调配计算。

## 2. Contributions

- 统一处理 RGB 与热红外、深度或事件组成的多模态跟踪输入。
- HMoE-Fuse 为整个片段选择计算容量不同的专家，学习按时序上下文自适应融合。
- 训练时用结构化视频遮蔽模拟缺失，评测区分标准和缺失协议。

## 3. Method

![原文 Fig. 2 FlexTrack 架构](/images/tracking/flextrack/fig2.png)

**Fig. 2。** 视频编码器输出搜索区域及历史片段的 token，HMoE-Fuse 将它们联合处理。门控以片段为单位选择两个专家，异构性来自专家隐藏维度不同；线性注意力补充跨 token 交互，预测头输出目标框。

![原文 Fig. 3 视频级遮蔽](/images/tracking/flextrack/fig3.png)

**Fig. 3。** 对照逐 token 独立遮蔽和跨帧固定空间遮蔽。作者先设搜索区域的模态遮蔽模式，再按概率生成片段遮蔽模式，模拟模态可用性变化，同时保留可从其他时刻或模态读取的空间线索。

## 4. 实验

![原文 Table 3 完整 RGB-T 基准](/images/tracking/flextrack/table3.png)

**Table 3。** 完整 LasHeR 为 77.3/62.0（P/AUC），RGBT234 为 92.7/69.9（MPR/MSR）。这组结果用于检查缺失鲁棒性的设计是否也能维持完整输入表现。

![原文 Table 5 缺失条件下的跨传感器对比](/images/tracking/flextrack/table5.png)

**Table 5。** LasHeR-Miss 上达到 65.1/52.3，RGBT234-Miss 上达到 84.1/62.6。原表也报告 DepthTrack-Miss 和 VisEvent-Miss，分别对应深度、事件输入，指标定义按数据集区分。

![原文 Table 6 遮蔽策略消融](/images/tracking/flextrack/table6.png)

**Table 6。** 移除视频级遮蔽后，LasHeR-Miss 精度从 65.1 降至 61.3，VisEvent-Miss 从 72.8 降至 66.3。完整 VisEvent 的变化较小，说明这项设置的收益主要出现在缺失测试样本。

![原文 Table 7 HMoE 消融](/images/tracking/flextrack/table7.png)

**Table 7。** LasHeR-Miss 精度在完整 HMoE-Fuse 下为 65.1，移除门控为 63.1，移除线性注意力为 61.8，移除 HMoE 为 60.5。可对应回 Fig. 2 三项改动的位置。

![原文 Fig. 4 专家选择定性分析](/images/tracking/flextrack/fig4.png)

**Fig. 4。** 作者将同一片段的 50% 与 20% 缺失率并列，并比较完整输入下难易不同的场景。该图显示复杂输入倾向触发更宽的专家，支持路由随输入改变的解释，样例规模有限。

## 5. 阅读结论

FlexTrack 的比较变量是能否用不同容量的专家消化现有信息。与 IPL 的提示恢复、TMKD 的蒸馏对比时，宜对齐缺失比例和缺失时长，再同时报告性能与计算开销。

## 相关笔记

- [IPL](/posts/8e41fa2/)
- [TMKD](/posts/3c92bd1/)
- [OneTrackerV2](/posts/e2332df8/)
