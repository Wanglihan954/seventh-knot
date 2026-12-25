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
updated: 2026-12-25 19:45:44
abbrlink: "84d7c22"
---

**✨ 导读** · 配准依赖共性，融合需要互补。ME-PMA 共享编码，用两条特征流和逐级对齐处理这一冲突。

<!-- more -->

**作者** · Yida Chen、Yafei Zhang、Huafeng Li、Zhengtao Yu、Yu Liu

**单位** · 昆明理工大学、合肥工业大学

**论文标题** · Joint multi-view embedding with progressive multi-scale alignment for unaligned infrared-visible image fusion

[论文原文](https://doi.org/10.1016/j.inffus.2025.103960) · [官方项目](https://github.com/yidamyth/ME-PMA)

## 🔍 研究背景

配准希望保留两路共同的结构以建立对应，融合还需要保留各自的纹理和热信息。ME-PMA 让两项任务共享编码器，再从候选特征库分别选取所需特征，以解决表征需求之间的冲突。

## 🔥 核心贡献

共享编码与任务分流、多视图偏移和跨尺度传递，以及同权重的跨数据集验证。

## 🛠️ 研究方法

![作者原图｜编码、对齐与解码](/images/multimodal-papers/ME-PMA/figure1.png)

**作者原图｜编码、对齐与解码** · 共用编码器，配准与融合使用不同的特征流。

![作者原图｜多视图偏移与渐进对齐](/images/multimodal-papers/ME-PMA/figure2.png)

**作者原图｜多视图偏移与渐进对齐** · 当前尺度的校正与参考信息共同支持下一尺度预测。

![原文图 3｜UIB Block](/images/multimodal-papers/ME-PMA/paper-fig-3.png)

**原文图 3** · UIB Block 用 3、5、7 三种卷积核提取局部结构，供跨模态交互与后续形变估计使用。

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

### 主实验 · 配准与融合

![作者完整数据表｜串行配准后融合对照](/images/multimodal-papers/ME-PMA/figure5-1.png)

**作者仓库数据表｜串行配准后融合对照** · 对应原文图 6 的数据比较，涵盖 RoadScene、M3FD 和 MSRS。

![作者原图｜串行方法定性对照](/images/multimodal-papers/ME-PMA/figure3.png)

**作者原图｜串行方法定性对照** · 查看物体边缘如何随残余配准误差产生鬼影。

![作者完整数据表｜联合优化方法对照](/images/multimodal-papers/ME-PMA/figure6-1.png)

**作者仓库数据表｜联合优化方法对照** · 对应原文图 8 的数据比较，基线采用联合配准与融合方法。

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

RoadScene 的 200 对训练图像经仿射与弹性扰动生成错位输入。跨数据集评测另抽取 M3FD 50 对和 MSRS 40 对，并沿用相同权重。主实验因此说明了对合成错位的跨数据集泛化，真实双传感器视差仍需单独验证。

### 下游检测与分割

![原文表 1｜检测与分割](/images/multimodal-papers/ME-PMA/paper-table-1.png)

**表 1** · M3FD 检测的 mAP@50 为 0.784，SuperFusion 为 0.781，相差 0.3 个百分点。MSRS 分割的 mIoU 为 0.664，较表中次优结果 0.640 高 2.4 个百分点。两项增益的幅度应分别看。

![原文图 10｜M3FD 检测定性对照](/images/multimodal-papers/ME-PMA/paper-fig-10.png)

![原文图 11｜MSRS 分割定性对照](/images/multimodal-papers/ME-PMA/paper-fig-11.png)

**图 10–11** · 检测图看同一区域的漏框与框位置，分割图看行人轮廓和车辆边界是否接近右侧标注。

### 极端错位

![原文表 2｜极端错位的全部比较](/images/multimodal-papers/ME-PMA/paper-table-2.png)

**表 2** · 四组固定扰动分别为平移 4%、旋转 4°、平移 8% 和旋转 8°。平移从 4% 加到 8% 时，ME-PMA 的 VIF 从 0.7600 降到 0.6831，表明错位增大后仍有明显损失。

![原文图 12｜极端错位定性对照](/images/multimodal-papers/ME-PMA/paper-fig-12.png)

**图 12** · 每个场景并排给出四种扰动后的局部放大，可以追踪同一处物体边缘的重影是否随扰动加剧。

### 模块消融与超参数

![原文表 3｜模块消融](/images/multimodal-papers/ME-PMA/paper-table-3.png)

**表 3** · 去掉 MSPA 后，VIF 从 0.7877 降至 0.6802，QCV 从 636.7558 升至 1154.7442（越低越好）。完整模型在部分指标领先，单视图、各尺度和替换融合操作的各项得失可直接逐列比较。

![原文图 13｜模块消融的定性结果](/images/multimodal-papers/ME-PMA/paper-fig-13.png)

**图 13** · 对照完整模型、单视图和无 MSPA 三种设置，观察放大框里的结构是否错接，以及热目标是否留有轮廓。

![原文图 14｜损失权重敏感性](/images/multimodal-papers/ME-PMA/paper-fig-14.png)

**图 14** · 四个子图分别扫描一个损失权重，纵轴为 VIF。曲线的峰值说明论文的权重选择依据。

## ✨ 总结与我的理解

这篇最值得复用的是「共享编码、任务分流、逐级纠偏」。可以固定融合主干，对比同一套特征同时做两件事、分开选择特征、以及去除跨尺度传递三种配置，再按错位幅度分组看性能。
