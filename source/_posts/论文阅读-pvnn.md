---
title: "论文阅读｜PVNN：用固有速度坐标实现双曲神经网络"
categories:
  - 多模态
tags:
  - 双曲几何
  - 数值稳定性
  - 神经网络
venue: "ICLR 2026"
paper_url: "https://openreview.net/forum?id=UDIYU1X3vC"
code_url: "https://github.com/NickyoyoSu/PVNN"
description: "双曲空间的几何相同，坐标换了，有限精度下的计算表现会变。PVNN 从算子、网络层和实验三条线检验这一点。"
readmore: true
mathjax: false
date: 2026-12-25 15:06:00
updated: 2026-12-25 15:06:00
abbrlink: "856da91"
---

**✨ 导读** · 双曲空间的几何相同，坐标换了，有限精度下的计算表现会变。PVNN 从算子、网络层和实验三条线检验这一点。

**作者** · Ziheng Chen、Zihan Su、Bernhard Schölkopf、Nicu Sebe

**单位** · 特伦托大学、诺丁汉大学、马克斯·普朗克智能系统研究所

**论文标题** · Proper Velocity Neural Networks

[论文原文](https://openreview.net/forum?id=UDIYU1X3vC) · [官方项目](https://github.com/NickyoyoSu/PVNN)

<!-- more -->

## 🔍 研究背景

同一个双曲空间可以有不同坐标。庞加莱球用有界坐标表示远处的点，浮点计算会把它们挤到边界附近。双曲面嵌入需要满足闵可夫斯基约束。PVNN 关心如何保留双曲几何，同时减轻特定坐标表示的数值问题。

## 🔥 核心贡献

补齐 PV 黎曼算子、构造网络层、用压力测试和不同任务检验数值与模型表现。

## 🛠️ 研究方法

![定理 4.3｜PV 的黎曼算子](/images/multimodal-papers/PVNN/theorem4-3.png)

**定理 4.3｜PV 的黎曼算子** · 指数、对数、平行传输与测地距离的原文公式集中放在这里。

| 层/工具 | 读法 |
| --- | --- |
| PV 坐标与度量 | 坐标域覆盖整个欧氏空间，内积由位置相关度量定义 |
| 黎曼等距与算子 | 通过到庞加莱球的等距映射理解测地距离、指数映射、对数映射与平行传输 |
| 分类与全连接 | 用有符号超平面距离构造分数，在原点切空间重参数化 |
| 卷积与归一化 | 在 PV 坐标下组织局部特征，归一化比较陀螺运算与切空间近似 |

[原文 PDF](https://openreview.net/pdf?id=UDIYU1X3vC) · [官方代码与实验配置](https://github.com/NickyoyoSu/PVNN)

## 📊 基准与实验

![表 1｜失效率与违例率](/images/multimodal-papers/PVNN/table1.png)

**表 1｜失效率与违例率** · 先区分非有限结果与几何约束违例。

![表 2｜算子往返误差](/images/multimodal-papers/PVNN/table2.png)

**表 2｜算子往返误差** · 在相同精度下比较坐标实现。

![表 3｜梯度量级](/images/multimodal-papers/PVNN/table3.png)

**表 3｜梯度量级** · 结果限定在论文的半径与算子测试条件内。

![表 4｜图像分类](/images/multimodal-papers/PVNN/table4.png)

**表 4｜图像分类** · 固定 ResNet-18 比较几何分类头。

![表 5｜图节点分类](/images/multimodal-papers/PVNN/table5.png)

**表 5｜图节点分类** · Airport 相对最高基线 KNN 提升 5.86 个百分点。

![表 10｜序列分类](/images/multimodal-papers/PVNN/table10.png)

**表 10｜序列分类** · 比较同一任务的 MCC，并记录设置和不确定度。

- **Table 1、2** 区分域约束违例、非有限结果和算子往返误差。某组 FP32 压力测试无失败，覆盖的是给定输入和实现条件。
- **Table 5、6、7** 分开看节点分类、层类型和统计量计算代价。原文 Airport 为 97.96%；相对表内最高基线 KNN（92.10%）提升 5.86 个百分点。HNN++ 为 88.40%，两者相差 9.56 个百分点。
- 代码对不同应用采用不同层配置。复现时先比固定网络、不同几何坐标，然后再改变归一化或训练方案。

## 🧪 消融实验

![表 6｜切空间层与 PV 层](/images/multimodal-papers/PVNN/table6.png)

**表 6｜切空间层与 PV 层** · 逐数据集对照 FC 与 BN。

![表 7｜统计量算法](/images/multimodal-papers/PVNN/table7.png)

**表 7｜统计量算法** · 精度和拟合时间一起比较。

![表 8｜输入指数映射](/images/multimodal-papers/PVNN/table8.png)

**表 8｜输入指数映射** · 保留无映射与有映射两行。

![表 9｜激活函数](/images/multimodal-papers/PVNN/table9.png)

**表 9｜激活函数** · 同一数据集对照激活位置与类型。

## ✨ 总结与我的理解

等距性保证几何量在精确算术下等价；数值稳定性则由坐标参数化、运算顺序和精度决定。最有价值的复现是同时记录溢出率、梯度以及算子往返误差，再看这些误差是否传到最终任务指标。
