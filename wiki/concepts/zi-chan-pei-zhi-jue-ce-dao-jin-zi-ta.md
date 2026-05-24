---
type: concept
title: 资产配置决策倒金字塔
created: 2019-12-03
updated: 2019-12-03
tags: [资产配置, 理论框架, Hallerbach]
related: [jun-zhi-fang-cha-mo-xing, feng-xian-ping-jia-ce-lve, black-litterman-mo-xing, rpbl-zi-chan-pei-zhi-mo-xing]
sources: ["[201912031552]方正金工资产配置研究系列之一通过风险平价与BlackLitterman打.md"]
---
# 资产配置决策倒金字塔

"资产配置决策倒金字塔"概念由Hallerbach于2015年在《Risk-Based and Factor Investing》一书中提出，用于说明从简单策略到复杂策略，构建时所需预测信息量逐级递增的层次结构。

## 层次结构（从底到顶）

| 层级 | 所需信息 | 可构建策略 |
|------|---------|-----------|
| 底层 | 无需任何信息 | 等权策略 |
| 第二层 | 波动率 | 波动率倒数加权策略 |
| 第三层 | 完整协方差矩阵 | 最小波动率、最大分散化、[[feng-xian-ping-jia-ce-lve|风险平价]]策略 |
| 顶层 | 收益率 + 协方差矩阵 | [[jun-zhi-fang-cha-mo-xing|均值方差]]、最大夏普比率、[[black-litterman-mo-xing|B-L模型]] |

## 理论意义

该框架将经典资产配置模型分为两大类：

1. **均值方差类模型**：需要同时掌握资产的收益率和协方差信息，理论上能最大化收益风险比，但对收益率预测极其敏感
2. **风险配置类模型**：无需预测收益率，完全基于协方差矩阵构建，风险可控但收益偏低

[[rpbl-zi-chan-pei-zhi-mo-xing|RPBL模型]]的设计正是建立在这两类模型的互补性之上——以风险配置类模型（风险平价）提供稳健的先验基础，以均值方差类模型（B-L + 均值方差优化）提供收益增强能力。