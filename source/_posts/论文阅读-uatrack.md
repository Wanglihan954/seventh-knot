---
title: "论文阅读｜Uncertainty-Aware RGBT Tracking"
categories:
  - 视觉目标跟踪
tags:
  - "RGBT"
  - "模态失效"
  - "不确定性"
description: "利用模板状态和匹配证据估计不确定性，以增强表征、降低低质模态的影响，并控制动态模板更新。"
readmore: true
mathjax: true
venue: "IJCV 2026"
paper_url: "https://doi.org/10.1007/s11263-026-02878-0"
code_url: "https://github.com/dongdong2061/UATrack"
date: 2026-12-23 00:00:00
updated: 2026-12-23 00:00:00
abbrlink: "4f819ac"
---

> 图表取自原论文。原文编号保留在各图表旁。

## 论文信息

**作者** · Zhaodong Ding, Chenglong Li, Futian Wang, Jin Tang

**Venue** · IJCV 2026

- [论文出版页](https://doi.org/10.1007/s11263-026-02878-0)
- [作者代码与结果](https://github.com/dongdong2061/UATrack)

利用模板状态和匹配证据估计不确定性，以增强表征、降低低质模态的影响，并控制动态模板更新。

<!-- more -->

## 1. Motivation

两路图像都可用时，目标线索也会随光照、遮挡、相似干扰和热背景变化而变弱。UATrack 从模板可靠性入手，把不确定性用于模板表征和融合，并在更新时将首帧模板作为参照，减少错误候选长期污染模板。

## 2. Contributions

1. UREM 用连续模板状态的分布表示目标外观的不确定性。
2. UMFM 用模板与搜索区域的匹配证据估计各路可信度。
3. CTUM 同时比较初始模板和候选模板的质量与定位响应。

## 3. Method

![原文 Fig. 2 UATrack 整体架构](/images/tracking/uatrack/fig2.png)

**Fig. 2。** 初始模板与动态模板提供目标线索，搜索区域提供当前观测。先增强模板，再做证据融合，跟踪头给出预测；达到检查间隔后评估候选是否应该更新。

![原文 Fig. 3 UREM](/images/tracking/uatrack/fig3.png)

**Fig. 3。** 高斯建模把模板特征表达为均值和方差，状态转移与方差预测联合建模下一模板状态，训练时利用后续模板提供监督。这里的方差用于表达表征不确定性。

![原文 Fig. 4 UMFM 与质量感知](/images/tracking/uatrack/fig4.png)

**Fig. 4。** 用模板与搜索 token 的相关性形成非负证据，经主观逻辑得到不确定性，再做模态和 token 级加权。按常见证据 Dirichlet 记法，令类别数为 $K$、第 $i$ 类证据为 $e_i$，则强度与不确定度的关系可以集中写成：

$$
\alpha_i=e_i+1,\qquad S=\sum_{i=1}^{K}\alpha_i,\qquad u=\frac{K}{S}.
$$

CTUM 还会在相同搜索区域分别使用初始模板和候选模板，结合模板质量与最大分类响应决定是否更新。原文设置每 10 帧检查一次。

## 4. 实验

![原文 Table 1 四个标准基准的主对比](/images/tracking/uatrack/table1.png)

**Table 1。** GTOT 和 RGBT210 的 PR/SR 分别是 95.8/80.2、92.0/66.6，RGBT234 为 93.3/69.5，LasHeR 的 PR/NPR/SR 为 78.5/74.7/62.6，原表报告 52 FPS。四套为标准 RGBT 基准，读数对应质量变化下的表现。

![原文 Table 3 组件消融](/images/tracking/uatrack/table3.png)

**Table 3。** LasHeR 的 SR 从 OSTrack + DropTrack 初始化基线的 57.8，依次随 UMFM、CTUM、UREM 加入上升为 58.3、61.8、62.6。这是累加消融，后加入模块的增量要结合已经启用的组件理解。

![原文 Fig. 7 定性对比](/images/tracking/uatrack/fig7.png)

**Fig. 7。** 同时检查 RGB 与 TIR 两行。低照度与相似物体混淆可以在不同模态出现，联合阅读能看出融合抑制的是哪一路的干扰。

![原文 Fig. 8 失败案例](/images/tracking/uatrack/fig8.png)

**Fig. 8。** 两路目标线索同时很弱时，融合和模板更新都缺少可靠证据。原文的失败案例给出了这类边界条件。

## 5. 阅读结论

UATrack 对应连续变化的模态可信度。一个直接的比较是把它与 MV-RGBT 的专家切换放在同一输入协议中，观察两路都弱或有效性频繁交替时，软权重和硬选择的差异。

## 相关笔记

- [MV-RGBT](/posts/6d1efa8/)
- [FlexTrack](/posts/77c2e31/)
