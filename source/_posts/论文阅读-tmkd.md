---
title: "论文阅读｜Temporal Multimodal Knowledge Distillation for Modality-Missing RGBT Tracking"
categories:
  - 视觉目标跟踪
tags:
  - "RGBT"
  - "缺失模态"
  - "知识蒸馏"
description: "从完整双模态教师向缺失模态学生迁移跨帧关系、特征和定位响应，改善间歇缺失下的时序稳定性。"
readmore: true
mathjax: false
venue: "Pattern Recognition 2026"
paper_url: "https://doi.org/10.1016/j.patcog.2026.113991"
date: 2026-12-23 00:00:00
updated: 2026-12-23 00:00:00
abbrlink: "3c92bd1"
---

> 图表取自原论文。原文编号保留在各图表旁。

## 论文信息

**作者** · Rui Ruan, Yunlong Kang, Lei Liu, Jingpeng Sun, Chenglong Li, Jin Tang

**Venue** · Pattern Recognition 2026

- [论文出版页](https://doi.org/10.1016/j.patcog.2026.113991)

从完整双模态教师向缺失模态学生迁移跨帧关系、特征和定位响应，改善间歇缺失下的时序稳定性。

<!-- more -->

## 1. Motivation

单帧蒸馏可以让学生在当前帧接近教师，却未约束缺失帧与相邻完整帧的目标表征关系。TMKD 把跨帧一致性作为蒸馏对象，尤其关注模态状态变化时，同一目标的表征是否仍能连贯。

## 2. Contributions

- 训练时从同一序列的局部时间窗取多帧，在可见性与最大间隔约束下构造教师和学生配对。
- 分别蒸馏跨帧关系、判别特征和定位响应，并在 TBSI、BAT、OSTrack 上比较可迁移性。

## 3. Method

![原文 Fig. 2 TMKD 架构](/images/tracking/tmkd/fig2.png)

**Fig. 2。** 冻结教师处理完整配对帧。学生采用同架构，在训练时随机去掉 RGB 或 TIR，并以保留模态填充空缺输入。教师和三个蒸馏模块用于训练，部署时用学生跟踪。

| 蒸馏位置 | 模块 | 约束对象 |
| --- | --- | --- |
| 跨帧 | CRDM | 将同一目标多帧特征汇成原型，再比较各帧与原型的关系分布 |
| 特征 | DFD | 对齐归一化后的教师和学生多模态特征，强化可定位的目标线索 |
| 输出 | LRD | 依据 IoU 区分目标和非目标位置响应，分别迁移定位知识 |

跟踪损失由 focal、L1 和 GIoU 组成，训练目标在此基础上加上三个蒸馏项。CRDM 的原型来自同一序列的目标，随机抽取其他序列的帧无法替代这一关系。

## 4. 实验

![原文 Table 1 完整及缺失地面基准](/images/tracking/tmkd/table1.png)

**Table 1。** OSTrack + Copy 在 RGBT234-Miss 为 84.7/61.7（PR/SR），接入 TMKD 后为 85.6/62.5。在 LasHeR245-Miss 的 Copy 设置，PR/NPR/SR 从 66.1/61.6/52.7 到 67.2/62.6/54.0。按同一骨干、同一补偿方式横向读，每个格子才有可比性。

![原文 Table 2 无人机基准](/images/tracking/tmkd/table2.png)

**Table 2。** VTUAV 与 VTUAV176-Miss 提供无人机视角的补充验证。完整和缺失数据各列采用不同输入条件，性能差距需结合输入补偿方式解读。

![原文 Table 3 蒸馏分量消融](/images/tracking/tmkd/table3.png)

**Table 3。** LasHeR245-Miss 的 SR 从 48.3（无蒸馏）到 51.3（仅 CRDM），三个模块都启用时至 52.9。原文 Table 4 的同序列采样实验也显示，增加帧数并非单调提升，8 帧配置在多项指标上较优。

![原文 Fig. 6 代表性序列的跟踪结果](/images/tracking/tmkd/fig6.png)

**Fig. 6。** 看时间轴上缺失区间与曲线跳变是否重合，可进一步判断分数提升来自少量关键帧还是较长一段的稳定性。

![原文 Fig. 9 失败案例](/images/tracking/tmkd/fig9.png)

**Fig. 9。** 失败示例可与正常序列并读，重点看预测框何时偏离真值，以及缺失一路后另一路是否还保有可辨识的目标线索。

## 5. 阅读结论

TMKD 的对照重点是“同一骨干加不加蒸馏”。它还依赖训练时可取得完整配对数据，并能构造与部署相近的缺失样本。做新实验时可以单独改变掉帧比例和连续段长，检查 CRDM 擅长的时间尺度。

## 相关笔记

- [IPL](/posts/8e41fa2/)
- [SCDT](/posts/d3c3087/)
