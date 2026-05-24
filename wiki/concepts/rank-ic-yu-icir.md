---
type: concept
title: RANK_IC与ICIR
created: 2025-06-05
updated: 2025-06-05
tags: [因子评价, IC, 信息比率]
related: [etf-lun-dong-ce-lue, duo-yin-zi-jia-quan-fang-fa, cong-ming-qian-yin-zi]
sources: ["[202506051121]广发金工基于多因子加权的ETF轮动策略.md"]
---

# RANK_IC与ICIR

**RANK_IC**（秩相关系数）和**ICIR**（信息系数信息比率）是量化投资中衡量因子预测能力的核心评价指标。

## RANK_IC

RANK_IC是因子值与未来收益之间的Spearman秩相关系数，衡量因子的排序预测能力。相比Pearson相关系数，RANK_IC对异常值更稳健。

- 在选股策略中，优质因子的RANK_IC通常在10%左右
- 在[[etf-lun-dong-ce-lue|ETF轮动策略]]中，因子RANK_IC普遍低于选股端

## ICIR

ICIR = IC均值 / IC标准差，衡量因子预测能力的稳定性。

- ICIR越高，说明因子不仅有效，而且效果稳定
- 在[[duo-yin-zi-jia-quan-fang-fa|多因子加权]]中，ICIR加权是赋予因子权重的核心依据

## 在本维基中的应用

RANK_IC和ICIR作为通用因子评价指标，贯穿于多个研究中：

- [[cong-ming-qian-yin-zi|聪明钱因子]]2.0版本信息比率达3.74
- [[apm-yin-zi-mo-xing|APM因子模型]]使用类似评价框架
- [[zhou-qi-cheng-chang-yin-zi|周期成长因子]]年化IR达3.5
