---
title: "论文阅读｜BeyondFusion：共享潜空间里的红外超分与融合"
categories:
  - 多模态
tags:
  - 红外超分
  - 图像融合
  - 扩散模型
venue: "arXiv 2026"
paper_url: "https://arxiv.org/abs/2607.24110"
description: "同一套单步去噪器能读出超分红外与融合图。关键是让两路特征在注意力层跨位置交换。"
readmore: true
mathjax: false
date: 2026-12-25 15:06:00
updated: 2026-12-25 15:06:00
abbrlink: "82bf8a4"
---

**✨ 导读** · 同一套单步去噪器能读出超分红外与融合图。关键是让两路特征在注意力层跨位置交换。

**作者** · Minchong Chen、Xiaoyun Yuan、Minyu Cao、Jianing Zhang、Jun Zhang、Shuyang Liu、Xiaokang Yang

**论文标题** · BeyondFusion: Self-Aligned Latent Diffusion for Calibration-Free Infrared Super-Resolution and Infrared-Visible Fusion

[论文原文](https://arxiv.org/abs/2607.24110)

<!-- more -->

## 🔍 研究背景

移动设备上的红外图分辨率低，两路传感器还可能有视场差、视差和采样时间差。直接按同一像素坐标引入 RGB 纹理，可能把边缘补到错误位置。论文用共享去噪器处理两路潜变量，并提供红外超分和融合两个输出。

## 🔥 核心贡献

CMSA 跨模态潜 token 交互、训练侧错位增强、同一骨干支持超分和融合两种读出。

## 🛠️ 研究方法

![图 1｜框架、CMSA 和错位增强](/images/multimodal-papers/BeyondFusion/fig1.png)

**图 1｜框架、CMSA 和错位增强** · 注意力前合并序列，处理后恢复独立模态布局。

- **CMSA。** SD-Turbo 的普通层将两模态作为批次中的独立样本处理。在自注意力层前重排成共享 token 序列，产生跨位置交互；注意力结束后恢复各模态布局。
- **错位增强。** 在训练中合成位置和尺度不一致，削弱模型对同坐标对应的依赖。
- **双任务读出。** 超分对照高分辨率红外真值，融合使用伪参考及亮度、色度等约束。单步 U-Net 与 VAE 解码器以 LoRA 适配，可分训，也可联合训练。

[原文 Fig. 1、实拍 Fig. 4 和 Tables I–VIII](https://arxiv.org/html/2607.24110)

## 📊 基准与实验

![表 I｜红外超分主对比](/images/multimodal-papers/BeyondFusion/table1.png)

**表 I｜红外超分主对比** · 超分的像素保真和感知指标并非由同一方法领先。

![表 II｜真实移动采集](/images/multimodal-papers/BeyondFusion/table2.png)

**表 II｜真实移动采集** · 无参考质量分只能补充判断。

![图 4｜真实移动采集超分](/images/multimodal-papers/BeyondFusion/fig4.png)

**图 4｜真实移动采集超分** · 看轮廓以及细线是否连续，场景无高分辨率红外真值。

![表 III｜对齐融合与输入红外分辨率](/images/multimodal-papers/BeyondFusion/table3.png)

**表 III｜对齐融合与输入红外分辨率** · 对照不同源分辨率时，应说明统一的网络输入尺寸。

![表 IV｜错位融合](/images/multimodal-papers/BeyondFusion/table4.png)

**表 IV｜错位融合** · 同分辨率的横向比较与本方法跨分辨率的比较采用不同口径。

![图 7｜移动场景融合](/images/multimodal-papers/BeyondFusion/fig7.png)

**图 7｜移动场景融合** · 关注错位造成的重影和热目标轮廓。

![表 V｜分训与联训](/images/multimodal-papers/BeyondFusion/table5.png)

**表 V｜分训与联训** · 共享模型换来统一读出，超分指标相应回落。

![表 VI｜行人检测](/images/multimodal-papers/BeyondFusion/table6.png)

**表 VI｜行人检测** · 分别读对齐组与错位低分辨率组。

| 设置 | PSNR ↑ | SSIM ↑ | LPIPS ↓ |
| --- | ---: | ---: | ---: |
| CoRPLE | 30.47 | 0.8642 | 0.3206 |
| BeyondFusion 分训 | 30.38 | 0.8638 | 0.1658 |
| BeyondFusion 联训 | 29.88 | 0.8570 | 0.1884 |

CoRPLE 行来自 Table I，联训行来自 Table V。联训统一了交付过程，但三个超分指标都比该方法分训版退步。另有 80 场景、200 对移动实拍无高分辨率红外真值，主要结合定性图和无参考指标解释。64×64 红外错位组的零样本行人检测中，Grounded-SAM 的 mAP@0.5 为 0.8075，C-OPDR 对照为 0.7260。

## 🧪 消融实验

![表 VII｜超分消融](/images/multimodal-papers/BeyondFusion/table7.png)

**表 VII｜超分消融** · 有无 MA 与替换 CMSA 的结果要逐指标比较。

![表 VIII｜融合消融](/images/multimodal-papers/BeyondFusion/table8.png)

**表 VIII｜融合消融** · 错位增强改善结构相关分数，其他指标存在取舍。

## ✨ 总结与我的理解

生成的细节要按证据来源区分：红外传感器提供热响应，RGB 能提供结构参考，模型先验会补充两者都未分辨的纹理。实拍没有真值时，应优先检查新增边缘是否与两路输入一致，再看无参考分数。
