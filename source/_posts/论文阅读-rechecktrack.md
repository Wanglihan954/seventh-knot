---
title: "论文阅读｜A Robust RGBT Tracking Framework with Temporal Information Enhancement and Backward Trajectory Verification"
categories:
  - 视觉目标跟踪
tags:
  - RGBT
  - 时序建模
  - 长时跟踪
description: "RecheckTrack 用跨帧模态 token 与外观 token 强化在线表征，再通过回溯轨迹确认候选框。长时版本加入路径一致性和扩大搜索区域，用于找回漂移或丢失的目标。"
readmore: true
mathjax: false
venue: "Journal of King Saud University Computer and Information Sciences 2025"
paper_url: "https://doi.org/10.1007/s44443-025-00144-w"
date: 2026-12-24 00:00:00
updated: 2026-12-24 00:00:00
abbrlink: "c19ea42"
---

> 图表取自原论文，保留原文编号。

## 论文信息

**作者** · Huiwei Shi, Xiaodong Mu, Hao He, Chengliang Zhong, Peng Zhao

**Venue** · Journal of King Saud University Computer and Information Sciences 2025

- [论文出版页](https://doi.org/10.1007/s44443-025-00144-w)

RecheckTrack 用跨帧模态 token 与外观 token 强化在线表征，再通过回溯轨迹确认候选框。长时版本加入路径一致性和扩大搜索区域，用于找回漂移或丢失的目标。

<!-- more -->

## 1. 研究动机

当前帧与目标外观相似的候选可能属于另一个物体，尤其在相似干扰、快速运动、遮挡或相机运动时。只按单帧最高分选框会将一次误判带到后续帧。论文增加一个检验标准，看候选能否沿过去的观测回到与目标一致的位置。

## 2. 核心贡献

- 在双分支融合中引入两类时序 token，分别学习模态可靠区域与目标外观演化。
- 对候选做两阶段筛选，结合正反向跟踪一致性和外观相似度排序。
- 加入长时路径一致性和近似全局搜索，以覆盖局部搜索窗口之外。

## 3. 方法

![原文 Fig. 2 整体网络](/images/tracking/tie-btv/fig2.png)

**Fig. 2。** 左侧双分支跟踪网络编码可见光、热红外、模板与搜索区域。右侧复查网络对可疑帧的备选框再判断。复查开销取决于触发频率和需要检查的候选。

![原文 Fig. 3 跨帧 token 编码器](/images/tracking/tie-btv/fig3.png)

**Fig. 3。** 模态 token 让响应集中到信息质量更高且可能含目标的位置，外观 token 则描述目标形态与尺度随时间的变化。前者解决当前该信哪些区域，后者更新对目标外观的描述。

### 3.1 回溯确认

两阶段候选筛选先缩小待复查集合。复查结合外观相似度与双向轨迹一致性，要求候选的历史位置与参考轨迹相符。长时版本进一步按路径一致性挑选可用的回溯轨迹，并扩大搜索区域应对局部窗口已丢失目标的情况。

## 4. 实验

![原文 Table 2 主对比](/images/tracking/tie-btv/table2.png)

| 评测集 | 论文报告 | 指标顺序 |
| --- | --- | --- |
| VTUAV 短时 | 87.7 / 75.6 | MPR / MSR |
| VTUAV 长时 | 62.8 / 55.1 | MPR / MSR |
| LasHeR | 69.6 / 65.5 / 56.2 | PR / NPR / SR |
| RGBT234 | 88.7 / 65.0 | PR / SR |

**Table 2。** VTUAV 短时和长时要分开解读。长时评测更受目标离开视野、重新出现和局部搜索漂移影响。原表报告完整方法 10.2 FPS，与速度更快的底座比较时需纳入复查成本。

![原文 Table 7 重要组件消融](/images/tracking/tie-btv/table7.png)

**Table 7。** 同时报告短时、长时分组的 MPR/MSR 与速度，便于区分 token 增强与复查模块的作用。配置逐步加入组件，某一行的变化应和它实际新增的模块一起读。

![原文 Fig. 9 VTUAV 长时子集定性对比](/images/tracking/tie-btv/fig9.png)

**Fig. 9。** 从同一序列的多个时刻观察框的位置，重点是丢失前后是否回到同一个目标，以及恢复后能否持续跟住。

## 5. 阅读结论

RecheckTrack 适合与只改表征的时序跟踪器做对照。更有解释力的评估可以分别记录正常帧表现、失效后恢复时间与触发复查时的延迟。判断回溯有效性时，也要考虑历史轨迹自身已经漂移的情形。
