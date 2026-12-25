---
title: "论文阅读｜ATR：先检索热证据，再做非对齐 RGB-T 显著性检测"
categories:
  - 多模态
tags:
  - RGBT
  - 未配准
  - 显著目标检测
venue: "AAAI 2027（作者在 arXiv 标注已接收）"
paper_url: "https://arxiv.org/abs/2612.28143v2"
code_url: "https://github.com/Angknpng/ATR"
description: "当 RGB 和红外对不齐时，ATR 先检索热证据，再决定当前 RGB 位置是否值得借用它。"
readmore: true
mathjax: true
date: 2026-12-25 15:06:00
updated: 2026-12-25 15:06:00
abbrlink: "81c7a23"
---

**✨ 导读** · 当 RGB 和红外对不齐时，ATR 先检索热证据，再决定当前 RGB 位置是否值得借用它。

**作者** · Kunpeng Wang、Shuo Zhang、Qiao Lin Ye

**单位** · 南京林业大学、上海电机学院

**论文标题** · Seek Before Fusion: Adaptive Thermal Retrieval for Unaligned RGB-T Salient Object Detection

[论文原文](https://arxiv.org/abs/2612.28143v2) · [官方项目](https://github.com/Angknpng/ATR)

<!-- more -->

## 🔍 研究背景

非对齐 RGB-T 显著性检测需要输出显著区域掩码。即使把两路坐标对齐，红外也可能没有提供 RGB 所缺的判别证据。ATR 因此先问「热图里有什么有用」，再问「哪些位置应该用它」。

## 🔥 核心贡献

全图双原型检索；基于对比度的注入；在实拍、航拍与人工错位上分别检验。

## 🛠️ 研究方法

![图 3｜整体架构](/images/multimodal-papers/ATR/fig3.png)

**图 3｜整体架构** · 四层特征分别检索与增强，再由 DPT 风格解码器聚合。

![图 4｜热支撑检索](/images/multimodal-papers/ATR/fig4.png)

**图 4｜热支撑检索** · 前景和背景分别维护全图候选池，每池 32 个支撑。

![图 5｜两级路由](/images/multimodal-papers/ATR/fig5.png)

**图 5｜两级路由** · 每个 RGB token 从各池取 8 个。专家路由选择前景／背景比例，注入路由读取两组平均相似度的有符号差。

1. **热支撑检索。** 以 RGB 提供的前景／背景语义为查询，从整幅热图的 token 中检索相应支撑。查询和支撑可以来自不同空间位置。
2. **专家路由。** 三类专家分别建模前景增强、背景抑制与不注入。RGB 特征决定专家偏好，热支撑的判别对比度决定注入强度。两级控制使不可靠热证据可以逐渐退回零注入。
3. **显著图输出。** 增强后的 RGB 表征用于显著性预测。热支撑是任务相关证据，不提供可用于配准评测的形变场。

[原文方法图、Table 1 和 Fig. 6](https://arxiv.org/html/2612.28143v2)

### 两级路由如何合成

令 $\omega$ 为 RGB 专家路由器给出的前景占比，$\gamma$ 为热支撑对比度驱动的总体注入置信度。前景、背景、空专家的权重分别是

$$
w_{\mathrm{fg}}=\gamma\omega,\qquad
w_{\mathrm{bg}}=\gamma(1-\omega),\qquad
w_{\varnothing}=1-\gamma.
$$

三个权重之和为 1。空专家输出零，因而 $\gamma$ 接近零时，热分支的残差趋近零。两组候选的平均相似度差只用作路由输入，本身不等于注入权重。粗显著图由独立监督学习，检索使用停止梯度的副本。

## 📊 基准数据集

| 类别 | 基准 | 样本与用途 |
| --- | --- | --- |
| 自然实拍 | UVT20K | 10,000 对训练、10,000 对测试，模型只用该训练集训练 |
| 自然实拍 | UVT2000 | 2,000 对测试，用于跨库对照 |
| 航拍实拍 | UAV2400 | 1,200 对测试，检查跨视角表现 |
| 人工错位 | Un-VT5000、Un-VT1000、Un-VT821 | 2,500、1,000、821 对测试，使用随机仿射扰动 |

## 🧪 实验结果

![表 1｜六基准完整主对比](/images/multimodal-papers/ATR/table1.png)

**表 1｜六基准完整主对比** · 按自然场景、航拍、弱对齐三组解读。UAV2400 的绝对分数明显更低。

![图 6｜反射、遮挡和目标歧义](/images/multimodal-papers/ATR/fig6.png)

**图 6｜反射、遮挡和目标歧义** · 对照 RGB、热图、真值和输出，观察反射背景是否被当成前景。

| 评测情形 | 原文结果 |
| --- | --- |
| 弱对齐 Un-VT5000、Un-VT1000、Un-VT821 | 相对各自次优方法，F 指标分别提升 3.1、1.3、2.0 个百分点 |
| UAV2400 | 多种方法的绝对分数都偏低，论文将其与航空视角的域差异联系起来 |
| 参数量 | 27.39M 可训练参数，另有 85.67M 冻结的 DINOv3-B 骨干 |

读 Fig. 6 时先看错位方向，再看热图里的高响应究竟对应目标还是背景。真正值得关注的是加入热证据后分割是否改正 RGB 的歧义。

## 🧪 消融实验

![表 2｜总体组件消融](/images/multimodal-papers/ATR/table2.png)

**表 2｜总体组件消融** · UVT2000 的 RGB-only 为 0.677，去 TSR 为 0.695，去 SGE 为 0.708，完整为 0.730。

![表 3｜候选池消融](/images/multimodal-papers/ATR/table3.png)

**表 3｜候选池消融** · 仅前景、前景背景共池、分池分别为 0.709、0.721、0.730。

![表 4｜路由消融](/images/multimodal-papers/ATR/table4.png)

**表 4｜路由消融** · 相似度求和对照的背景注入为 0.68，完整配置为 0.16。

## ✨ 总结与我的理解

可借到我的多模态任务里的设计是「显式允许不融合」。验证时可以固定骨干，对比仅 RGB、总是注入、带空专家三种设置，再分别破坏 RGB 查询与红外输入，检查路由能否区分两类错误。
