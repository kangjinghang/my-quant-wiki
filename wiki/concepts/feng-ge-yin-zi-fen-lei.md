---
type: concept
title: 风格因子分类
created: 2020-02-05
updated: 2020-02-05
tags: [因子投资, 风格因子, 因子分类]
related: [yin-zi-yong-ji-du, zhao-shang-duo-yin-zi-ku, fan-zhuan-yin-zi-de-wei-guan-jie-gou]
sources: ["[202002050912]因子拥挤度指标及其择时作用机器学习视角下的考察.md"]
---
# 风格因子分类

将单因子合成为大类风格因子的分类框架。[[zhao-shang-ding-liang-ren-tong-tuan-dui|招商定量任瞳团队]]基于[[zhao-shang-duo-yin-zi-ku|招商多因子库]]将因子分为五大类，加上市值因子，共同构成因子拥挤度研究的对象。

## 五大类风格因子

| 大类 | 细分因子 | 性质 |
|------|---------|------|
| **价值** | BP_LR, EP_Fwd12M, SP_TTM 等 | 基本面 |
| **成长** | Gr_Q_Earning, Gr_Q_OpEarning, Gr_Q_Sale | 基本面 |
| **情绪** | EPS_FY0_R1M, Rating_R3M, TargetReturn | 量价/基本面混合 |
| **反转** | RTN_20D, RTN_60D, RTN_1200D | 量价 |
| **交易行为** | VolAvg_20D_240D, RealizedSkewness_240D, VolCV_20D 等 | 量价 |

## 因子性质与择时效果的关系

研究发现，拥挤度指标对**基本面类因子**（价值、市值、成长）的择时效果优于量价类因子：
- 基本面因子的Alpha属性相对较弱，拥挤度信号有一定增量信息
- 量价类因子（反转、交易行为）Alpha属性极强，持续做多效果优于择时

这一发现与[[fan-zhuan-yin-zi-de-wei-guan-jie-gou|反转因子的微观结构]]研究相呼应——反转因子在A股具有极强的Alpha属性。
