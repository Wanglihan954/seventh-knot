---
title: "论文阅读｜Shift-IISR：纠正可见光扩散先验的红外超分"
categories:
  - 多模态
tags:
  - 红外超分
  - 扩散模型
  - 域偏移
venue: "ACM Multimedia 2026"
paper_url: "https://arxiv.org/abs/2607.21174"
code_url: "https://github.com/Assassink8/Shift-IISR"
description: "图像变锐之后，还要检验灰度分布与边界位置。Shift-IISR 分别从时间条件和采样状态干预它们。"
readmore: true
mathjax: false
date: 2026-12-25 15:06:00
updated: 2026-12-25 15:06:00
abbrlink: "86eac52"
---

**✨ 导读** · 图像变锐之后，还要检验灰度分布与边界位置。Shift-IISR 分别从时间条件和采样状态干预它们。

**作者** · Yunpeng Hua、Hongwei Yu、Jiawei Li、Qiankun Liu、Huimin Ma、Jiansheng Chen

**单位** · 北京科技大学

**论文标题** · Decoupling Cross-Modality Manifold Discrepancy: Leveraging Visible Diffusion Priors for Infrared Super-Resolution

[论文原文](https://arxiv.org/abs/2607.21174) · [官方项目](https://github.com/Assassink8/Shift-IISR)

<!-- more -->

## 🔍 研究背景

可见光上预训练的超分模型会补出锐利纹理，却可能改变热图的灰度分布和边缘形态。Shift-IISR 把全局分布和局部结构送到去噪器的不同位置，推理时只需要低分辨率红外。

## 🔥 核心贡献

全局红外统计与局部结构分别调制去噪条件和状态，部署阶段只需要红外图。

## 🛠️ 研究方法

![图 2｜Shift-IISR 双路径](/images/multimodal-papers/Shift-IISR/fig2.png)

**图 2｜Shift-IISR 双路径** · GRM 写入时间嵌入，LSR 修改去噪状态。

![图 3｜GRM 模态特征提取](/images/multimodal-papers/Shift-IISR/fig3.png)

**图 3｜GRM 模态特征提取** · 可见光参与训练时的模态约束。

- **ResShift 底座。** 在潜空间里从低分辨率条件附近开始恢复高分辨率图。
- **GRM 全局调制。** 训练时用同场景可见光与红外帮助识别模态差异；推理时用红外特征调制时间嵌入。
- **LSR 局部细化。** 在低分辨率红外 latent 上提取并归一化 Sobel 梯度，作为反向采样状态的结构约束。反向过程早期较强，后期减弱。

[原文 Fig. 2、Fig. 3 和实验表](https://arxiv.org/html/2607.21174) · [官方代码](https://github.com/Assassink8/Shift-IISR)

## 📊 基准与实验

![表 1｜M3FD 三个子集完整主比较](/images/multimodal-papers/Shift-IISR/table1.png)

**表 1｜M3FD 三个子集完整主比较** · 同一设置下对照 PSNR、LPIPS 与 SSIM，三项回答不同问题。

![图 4｜超分定性对比](/images/multimodal-papers/Shift-IISR/fig4.png)

**图 4｜超分定性对比** · 看局部边界和弱对比区域。

![图 5｜灰度直方图](/images/multimodal-papers/Shift-IISR/fig5.png)

**图 5｜灰度直方图** · 统计分布相似不能单独验证像素位置。

![图 6｜检测和分割](/images/multimodal-papers/Shift-IISR/fig6.png)

**图 6｜检测和分割** · 整体指标和逐类收益应分开看。

| M3FD ×4，Set15 | PSNR ↑ | LPIPS ↓ | SSIM ↑ |
| --- | ---: | ---: | ---: |
| CoRPLE | 33.441 | 0.195 | 0.924 |
| Shift-IISR | 33.375 | 0.156 | 0.927 |

三个子集同样呈现 LPIPS 与 SSIM 领先、PSNR 低于 CoRPLE 的排序。M3FD 消融里，底座仅开 LSR 时 SSIM 达 0.925，两模块并用达到 0.931；LPIPS 从 0.212 降至 0.174。这个消融与多子集主表的汇总口径不同。

## 🧪 消融实验

![表 2｜GRM 与 LSR 完整消融](/images/multimodal-papers/Shift-IISR/table2.png)

**表 2｜GRM 与 LSR 完整消融** · 先看单独启用，再看两项合用是否继续获益。

## ✨ 总结与我的理解

GRM 解决灰度统计倾向，LSR 解决边缘位置，两种证据都要验证。直方图一致不代表位置正确，检测分数上升也不能证明辐射测量准确。与 BeyondFusion 对比时，先区分推理是否有 RGB 参考，再谈模型对跨模态先验的依赖。
