---
title: "论文阅读｜Modality-missing RGBT Tracking: Invertible Prompt Learning and High-quality Benchmarks"
categories:
  - 视觉目标跟踪
tags:
  - "RGBT"
  - "缺失模态"
  - "数据集"
description: "以可用模态生成缺失支路的提示，通过逆向重建保留源模态信息。论文同时发布三套模拟缺失基准。"
readmore: true
mathjax: false
venue: "IJCV 2025"
paper_url: "https://doi.org/10.1007/s11263-024-02311-4"
date: 2026-12-23 00:00:00
updated: 2026-12-23 00:00:00
abbrlink: "8e41fa2"
---

> 图表取自原论文。原文编号保留在各图表旁。

## 论文信息

**作者** · Andong Lu, Jiacong Zhao, Chenglong Li, Jin Tang, Bin Luo

**Venue** · IJCV 2025

- [论文出版页](https://doi.org/10.1007/s11263-024-02311-4)

以可用模态生成缺失支路的提示，通过逆向重建保留源模态信息。论文同时发布三套模拟缺失基准。

<!-- more -->

## 1. Motivation

热红外传感器自校准、传输中断等因素会使某一路在部分时间缺帧。对一个期待双路输入的跟踪器，填零会改变输入分布，复制另一路会重复已有信息，通用图像转换生成的细节也未必有助于定位。作者把恢复的对象定为跟踪器需要的**提示特征**。

## 2. Contributions

- 用可逆提示器 IPer 生成缺失模态的提示，并用反向重建约束保留可用模态的信息。
- 将提示嵌入多层特征提取，加入任务对齐，使生成特征服务于分类和定位。
- 建立三套缺失模态基准，并统一 Copy、GAN、Zero 补偿对照。

## 3. Method

![原文 Fig. 3 整体架构](/images/tracking/ipl/fig3.png)

**Fig. 3。** 完整样本提供任务对齐的参照。单路缺失时，IPer 以可用模态生成缺失支路的提示，在多个骨干层逐步注入，再用跟踪头预测目标框。训练同时要看任务预测和反向重建。

![原文 Fig. 5 可逆提示器](/images/tracking/ipl/fig5.png)

**Fig. 5。** 正向生成提示，反向经对应变换恢复输入表征。这里的“可逆”约束信息保留，与能否唯一推断真实热红外观测是两个问题。深层注入允许每一层只承担该尺度的增量适配。

## 4. Benchmark 与实验

![原文 Fig. 6 缺失模式](/images/tracking/ipl/fig6.png)

**Fig. 6。** 长时间缺失、两路切换缺失和随机缺失是基础模式。前两类分别与随机缺失组合，再加入 30%、60%、90% 三档缺失率，得到 15 种模式与比例组合。原文先按序列长度排序，再分批在各组随机分配，以平衡长短序列。

| 派生基准 | 序列数 | 总帧数 | 缺失帧数 |
| --- | ---: | ---: | ---: |
| RGBT234-Miss | 234 | 116.7K | 69.2K |
| LasHeR245-Miss | 245 | 220.7K | 133.2K |
| VTUAV176-Miss | 176 | 631.5K | 368.5K |

### 4.1 主结果

![原文 Table 4 地面数据对比](/images/tracking/ipl/table4.png)

**Table 4。** RGBT234-Miss 上 IPL 为 82.0/59.4（PR/SR），TBSI + Copy 为 76.1/55.2。LasHeR245-Miss 上 IPL 为 61.7/56.8/49.4（PR/NPR/SR）。读表时要同时看完整输入和缺失输入两栏，后者还受补偿策略影响。

![原文 Table 5 VTUAV 对比](/images/tracking/ipl/table5.png)

**Table 5。** VTUAV176-Miss 上 IPL 为 80.9/68.5，OSTrack RGB-T + Copy 为 63.3/54.5，差 17.6/14.0 个百分点。VTUAV 使用自己的训练集，跨平台结果应按原文训练协议解释。

### 4.2 消融与定性

![原文 Table 6 缺失设置下的消融](/images/tracking/ipl/table6.png)

**Table 6。** 关注只在首层放 IPer 的 shallow 配置与多层 deep 配置，以及任务对齐是否加入。深浅比较回答的是提示注入位置与层数的作用。

![原文 Fig. 11 代表性序列](/images/tracking/ipl/fig11.png)

**Fig. 11。** 沿时间看缺失区间和曲线波动，比单独看某一帧更能检验是否出现持续漂移。

## 5. 阅读结论

IPL 同时适合作为缺失数据构造协议和恢复式基线。复用时应记录缺失率、缺失连续长度、失效的一路以及补偿策略。与 TMKD 对照，可追问提示恢复和跨帧关系蒸馏在长段缺失时各自保留了什么。

## 相关笔记

- [TMKD](/posts/3c92bd1/)
- [FlexTrack](/posts/77c2e31/)
