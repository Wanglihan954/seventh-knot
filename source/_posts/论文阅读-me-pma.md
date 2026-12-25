---
title: "论文阅读｜ME-PMA：多视图嵌入与渐进多尺度对齐"
categories:
  - 多模态
tags:
  - 图像配准
  - 图像融合
  - 未配准
venue: "Information Fusion 2026"
paper_url: "https://doi.org/10.1016/j.inffus.2025.103960"
code_url: "https://github.com/yidamyth/ME-PMA"
description: "配准依赖共性，融合需要互补。ME-PMA 共享编码，用两条特征流和逐级对齐处理这一冲突。"
readmore: true
mathjax: false
date: 2026-12-25 15:06:00
updated: 2026-12-25 15:06:00
abbrlink: "84d7c22"
---

**✨ 导读** · 配准依赖共性，融合需要互补。ME-PMA 共享编码，用两条特征流和逐级对齐处理这一冲突。

**作者** · Yida Chen、Yafei Zhang、Huafeng Li、Zhengtao Yu、Yu Liu

**单位** · 昆明理工大学、合肥工业大学

**论文标题** · Joint multi-view embedding with progressive multi-scale alignment for unaligned infrared-visible image fusion

[论文原文](https://doi.org/10.1016/j.inffus.2025.103960) · [官方项目](https://github.com/yidamyth/ME-PMA)

<!-- more -->

## 🔍 研究背景

配准希望保留两路共同的结构以建立对应，融合还需要保留各自的纹理和热信息。ME-PMA 让两项任务共享编码器，再从候选特征库分别选取所需特征，以解决表征需求之间的冲突。

## 🔥 核心贡献

共享编码与任务分流、多视图偏移和跨尺度传递，以及同权重的跨数据集验证。

## 🛠️ 研究方法

![作者原图｜编码、对齐与解码](/images/multimodal-papers/ME-PMA/figure1.png)

**作者原图｜编码、对齐与解码** · 共用编码器，配准与融合使用不同的特征流。

![作者原图｜多视图偏移与渐进对齐](/images/multimodal-papers/ME-PMA/figure2.png)

**作者原图｜多视图偏移与渐进对齐** · 当前尺度的校正与参考信息共同支持下一尺度预测。

| 模块 | 我怎么理解它 |
| --- | --- |
| 共享特征编码器 | 建立候选特征库，为配准与融合提供不同特征流 |
| 多视图偏移估计 | 从不同特征视角预测广义偏移，作为后续特征对齐的中间量 |
| MSPA | 当前尺度逐步对齐，再把校正结果传到下一尺度，形成尺度内和跨尺度两层渐进 |
| 解码器 | 用对齐后的特征生成最终融合图 |

「多视图」主要指同一输入的多种特征表征。「广义偏移」服务于特征融合，不能仅凭最终图像外观把它解释成可独立验证的像素对应。

### 为什么推理只有一个阶段，训练却分两段

先用已对齐图像训练编码与融合，再固定已训练主干，用错位输入训练对齐部分。推理只跑一次统一的特征对齐与融合流程，直接输出融合图。[正式论文](https://www.sciencedirect.com/science/article/pii/S156625352501022X) · [官方架构图、结果图表和脚本](https://github.com/yidamyth/ME-PMA#6-experiment-results)

## 📊 基准与实验

![作者完整表 1｜串行配准后融合对照](/images/multimodal-papers/ME-PMA/figure5-1.png)

**作者完整表 1｜串行配准后融合对照** · RoadScene、M3FD 和 MSRS 三组完整保留。

![作者原图｜串行方法定性对照](/images/multimodal-papers/ME-PMA/figure3.png)

**作者原图｜串行方法定性对照** · 查看物体边缘如何随残余配准误差产生鬼影。

![作者完整表 2｜联合优化方法对照](/images/multimodal-papers/ME-PMA/figure6-1.png)

**作者完整表 2｜联合优化方法对照** · 和上一张表采用不同的参照方法集合。

![作者原图｜联合方法定性对比](/images/multimodal-papers/ME-PMA/figure4.png)

**作者原图｜联合方法定性对比** · 逐行检查形变后仍保留哪些热信息和可见纹理。

![作者原图｜配准指标](/images/multimodal-papers/ME-PMA/figure7.png)

**作者原图｜配准指标** · 官方说明为三套数据的均值。

![作者原图｜串行方案计算比较](/images/multimodal-papers/ME-PMA/figure8.png)

**作者原图｜串行方案计算比较** · 同时读 VIF、FLOPs 和参数量。

![作者原图｜联合方案计算比较](/images/multimodal-papers/ME-PMA/figure9.png)

**作者原图｜联合方案计算比较** · 图中纵轴为融合指标，不能作为配准精度读取。

| 项目 | 复现时应保留的条件 |
| --- | --- |
| RoadScene | 221 对原始已配准图像，200 对训练、21 对测试 |
| M3FD / MSRS | 沿用相同权重，明确测试子集及扰动配置 |
| 有无对齐模块 | 官方仓库用 `test_phase2.py` 测未对齐端到端流程，用 `test.py` 测已对齐直接融合 |
| 指标 | 配准用 MI、MS-SSIM、NCC 等；融合另用信息、边缘与感知指标 |
| 下游 | 检测与分割要固定训练协议，检查输入替换是否真的提高任务分数 |

公开仓库给出了串行配准加融合、联合方法两套比较图表。读图时重点看小目标边缘、交叠区域和大的非线性错位，逐列看指标方向。公开说明支持跨数据集沿用权重；真实跨传感器视差的覆盖范围仍应单独验证。以上两张完整表来自作者仓库，正式论文其余实验表和消融仍待 PDF 核对。

## ✨ 总结与我的理解

这篇最值得复用的是「共享编码、任务分流、逐级纠偏」。可以固定融合主干，对比同一套特征同时做两件事、分开选择特征、以及去除跨尺度传递三种配置，再按错位幅度分组看性能。
