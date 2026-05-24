---
type: entity
title: 招商多因子库
created: 2020-02-05
updated: 2020-02-05
tags: [数据集, 因子库, 招商证券]
related: [zhao-shang-ding-liang-ren-tong-tuan-dui, yin-zi-yong-ji-du, feng-ge-yin-zi-fen-lei]
sources: ["[202002050912]因子拥挤度指标及其择时作用机器学习视角下的考察.md"]
---
# 招商多因子库

招商证券定量研究团队维护的多因子数据库，包含多个细分因子的暴露度数据，是[[zhao-shang-ding-liang-ren-tong-tuan-dui|招商定量任瞳团队]]因子拥挤度研究的数据基础。

## 五大类风格因子体系

基于因子库中的细分因子，以等权方式合成了五大类[[feng-ge-yin-zi-fen-lei|风格因子]]：

| 大类因子 | 细分因子 |
|---------|---------|
| **价值** | BP_LR, EP_Fwd12M, SP_TTM 等5个描述子 |
| **成长** | Gr_Q_Earning, Gr_Q_OpEarning, Gr_Q_Sale |
| **情绪** | EPS_FY0_R1M, Rating_R3M, TargetReturn |
| **反转** | RTN_20D, RTN_60D, RTN_1200D |
| **交易行为** | VolAvg_20D_240D, RealizedSkewness_240D, VolCV_20D 等7个描述子 |

此外，研究中还包含市值因子，与五大类风格因子共同构成因子拥挤度分析的对象。
