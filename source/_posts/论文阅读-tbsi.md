---
title: "论文阅读｜TBSI：以模板为桥连接双模态搜索区域"
categories:
  - 视觉目标跟踪
tags:
  - RGBT
  - 模态融合
  - Transformer
venue: "CVPR 2023"
paper_url: "https://openaccess.thecvf.com/content/CVPR2023/html/Hui_Bridging_Search_Region_Interaction_With_Template_for_RGB-T_Tracking_CVPR_2023_paper.html"
description: "TBSI 让模板 token 充当中介，从 RGB 和 TIR 搜索区域收集目标上下文，再将有用线索送回两个模态。"
readmore: true
date: 2026-12-25 13:55:00
updated: 2026-12-25 13:55:00
abbrlink: "724bec3"
---

> 图表取自原论文，保留原文编号。

TBSI 让模板 token 充当中介，从 RGB 和 TIR 搜索区域收集目标上下文，再将有用线索送回两个模态。

[论文出版页](https://openaccess.thecvf.com/content/CVPR2023/html/Hui_Bridging_Search_Region_Interaction_With_Template_for_RGB-T_Tracking_CVPR_2023_paper.html)

<!-- more -->

## 1. 研究动机

直接让两路完整搜索区域交互，容易同时传播背景噪声。只融合少量候选框则可能丢掉目标周围的环境线索。模板提供一个与目标相关的中介，可以先筛选上下文再跨模态交换。

## 2. 方法

![原文 Fig. 2 TBSI 总体架构](/images/tracking/tbsi/fig2.png)

骨干编码模板与搜索 token。在指定层，模板中介先聚合两个搜索区域中的上下文，再把跨模态线索分发回搜索区域。同时用中介补充原模板表征。这里的模板更新发生在特征交互里，读实验时要和外部维护动态模板的机制区分开。

## 3. 实验

![原文 Table 1 LasHeR 主比较](/images/tracking/tbsi/table1.png)

使用 ViT-Base 和 SOT 预训练时，LasHeR 为 69.2/65.7/55.6（PR/NPR/SR）。同骨干换 ImageNet 预训练为 63.8/60.2/50.6，原表两者均为 36.2 FPS。预训练配置应作为比较条件保留。

![原文 Table 4 模板桥接与更新消融](/images/tracking/tbsi/table4.png)

同一组消融里，直接交互版本的 SR 为 47.4，移除模板更新为 49.7，完整模型为 50.6。完整模型的这一行对应消融设置，不能和主表的 SOT 配置混用。

![原文 Fig. 4 代表性序列](/images/tracking/tbsi/fig4.png)

对照不同时间点的目标框，判断光照或相似目标干扰后是否仍能保持正确定位。示例帮助解释现象，平均收益仍看对比表。

## 4. 阅读结论

TBSI 和 CAFormer 都在减轻跨模态匹配噪声。TBSI 的控制点是搜索区域之间的信息通道，CAFormer 则改动注意力相关图。将两者放进同一骨干、预训练和数据设置，比较才更直接。
