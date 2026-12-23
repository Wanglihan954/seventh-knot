---
title: "论文阅读｜MambaVT: Spatio-Temporal Contextual Modeling for Robust RGB-T Tracking"
categories:
  - 视觉目标跟踪
tags:
  - RGBT
  - Mamba
  - 时序建模
description: "MambaVT 用 Vision Mamba 编码多帧 RGB–T 模板、当前搜索区域及近期历史框，同时建模长期外观和短期运动。论文在多套 RGB–T 数据上比较跟踪质量、模型大小与速度，并分析运动提示在困难场景下的效果。"
readmore: true
mathjax: false
venue: "IEEE Transactions on Circuits and Systems for Video Technology 2025"
paper_url: "https://doi.org/10.1109/TCSVT.2025.3557992"
code_url: "https://github.com/laisimiao/MambaVT"
date: 2026-12-24 00:00:00
updated: 2026-12-24 00:00:00
abbrlink: "b36f27d"
---

> 图表取自原论文，保留原文编号。

## 论文信息

**作者** · Simiao Lai, Chang Liu, Jiawen Zhu, Ben Kang, Yang Liu, Dong Wang, Huchuan Lu

**Venue** · IEEE Transactions on Circuits and Systems for Video Technology 2025

- [论文出版页](https://doi.org/10.1109/TCSVT.2025.3557992)
- [作者代码与结果](https://github.com/laisimiao/MambaVT)

MambaVT 用 Vision Mamba 编码多帧 RGB–T 模板、当前搜索区域及近期历史框，同时建模长期外观和短期运动。论文在多套 RGB–T 数据上比较跟踪质量、模型大小与速度，并分析运动提示在困难场景下的效果。

<!-- more -->

## 1. 研究动机

单帧模板匹配在外观变化时可能拿着过时的模板找目标，也难利用运动趋势区分外观相似的邻近对象。论文把过去的信息分成两类，较远帧提供不同外观，近帧坐标提供局部运动线索。

## 2. 核心贡献

1. 长距离跨帧模板集成，让外观建模利用多时刻的双模态图像。
2. 用近期历史框的坐标提示补足短期运动线索。
3. 在双向 Mamba 中统一处理视觉 token 和坐标 token，并比较不同扫描、采样和序列组织方式。

## 3. 方法

![原文 Fig. 2 MambaVT 整体架构](/images/tracking/mambavt/fig2.png)

**Fig. 2。** 多帧模板与当前搜索区域经过 patch embedding，历史框经过坐标嵌入。视觉和位置序列一起送入双向 Mamba，搜索区域的输出供定位头使用。双向扫描作用于当前输入序列，历史提示来自已处理帧。

| 时间信息 | 来源 | 作用与边界 |
| --- | --- | --- |
| 长期外观 | 多个时刻的双模态模板图像 | 帮助适应视角、形态和照明变化；错误模板可能进入记忆 |
| 短期运动 | 近期预测框的相对坐标 | 对短期位置变化提供约束；连续错框会污染运动提示 |

作者采用分阶段训练，先让模型学习多模板视觉匹配，再接入历史坐标提示。原文第二阶段使用前 7 帧相对坐标，跟踪时以队列维护近期预测位置。

## 4. 实验

![原文 Table I 四个基准主对比](/images/tracking/mambavt/table1.png)

**Table I。** 同时比较精度、参数量和速度。MambaVT-M 在 GTOT 上达到 95.2% PR 和 78.6% SR，较小的 MambaVT-S 保持超过 45 FPS。不同数据集和设备下的 FPS 应按原表标注解释，不能直接归因于骨干差异。

![原文 Table III 模板数量和坐标长度](/images/tracking/mambavt/table3.png)

**Table III。** 左右分别改变模板帧数和历史坐标数。LasHeR 的坐标长度从 3 增至 7 时，SR 从 56.7 到 57.5；延长至 63 时为 56.5。这个对照反映更长的运动历史可能带入过时位置。

![原文 Fig. 6 运动提示定性结果与失败案例](/images/tracking/mambavt/fig6.png)

**Fig. 6。** 上部对照加运动提示前后，下部展示 Frame Loss 与 Hyaline Occlusion 等失败。连续有效的预测历史能帮助下一帧定位，一旦队列积累错误，位置提示也会跟着不可靠。

## 5. 阅读结论

MambaVT 适合做时序特征基线。复现实验可以分别关闭多模板与历史坐标，观察外观变化和快速位移子集，再记录精度与吞吐。与具备显式失准处理的跟踪器比较时需要对齐数据协议。
