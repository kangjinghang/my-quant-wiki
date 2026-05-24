---
type: entity
title: Factor Zoo因子库
created: 2025-09-08
updated: 2025-09-08
tags: [因子库, 中信建投, 量化因子]
related: [alpha-158-yin-zi-ji, fen-zhong-yin-zi-mo-xing, zhong-xin-jian-tou-jin-gong-ji-ji-jin-yan-jiu-tuan-dui]
sources: ["[202509080930]逐鹿Alpha专题报告二十八分钟因子模型.md"]
---
# Factor Zoo因子库

中信建投金工及基金研究团队前期构建的系统化因子库，从振幅、标准差、高阶矩、成交占比、流动性、动量、量价相关性、极值位置等多个维度构建了数千个因子。

## 因子筛选

在对每类因子的日内规律进行深入分析后，筛选出预测效果好且相关性低的有效因子子集。

## 跨时间尺度普适性

一个重要发现是：Factor Zoo因子最初为预测周线级别收益而设计，但在剔除降频算子后，在分钟频率的模型中依然展现出强大的预测力。在LightGBM特征重要性排序中，Factor Zoo系列因子整体排名优于专门为高频设计的[[alpha-158-yin-zi-ji|Alpha158]]因子集。

## 在分钟因子模型中的应用

经过特征重要性筛选后保留的核心因子示例：
- Max(high, 240) / Min(low, 240) - 1
- Mad(high, 240) / close
- UpStd(close / Ref(close, 4) - 1, 240)
- Kurt(close / Ref(close, 4) - 1, 240)
- Corr(Ref(high, 1), volume, 237)
- Peak(close, 240)
- Min(close / Ref(close, 7) - 1, 240)

这一跨时间尺度普适性的发现，为因子研究方法论提供了重要启示：优质因子的预测力可能不受原始设计时间尺度的限制。