---
type: concept
title: 筹码分布统计因子
created: 2025-08-31
updated: 2025-08-31
tags: [选股因子, 筹码理论, 统计特征]
related: [chou-ma-fen-bu, chou-ma-ji-zhong-du-yin-zi, chou-ma-huan-shou-yin-zi, chou-ma-ying-li-yin-zi]
sources: ["[202508311649]筹码分布因子系统构建.md"]
---
# 筹码分布统计因子

## 定义

筹码分布统计因子是利用统计学指标对[[chou-ma-fen-bu|筹码分布]]的形状特征进行量化描述的因子系列，包括峰度（kurtosis）、变异系数（coeff_of_var）、偏度等共7个因子。

## 因子构建

基于筹码分布数据，计算分布的统计学特征：
- **峰度（kurtosis）**：衡量筹码分布的尖峰/扁平程度
- **变异系数（coeff_of_var）**：衡量筹码分布的离散程度
- 其他统计特征指标

## 绩效表现

七个因子中选股能力相对较好的为kurtosis因子：

| 因子 | IC均值 | 年化IC_IR | 年化多空收益 | 夏普比率 |
|---|---|---|---|---|
| kurtosis | -3.74% | -2.59 | 13.53% | 2.29 |
| coeff_of_var | -3.74% | -2.59 | 13.53% | 2.29 |

kurtosis因子分层效果区分度较高，Q1组相对Q10组具有约13.56%的超额收益（Q1达11.16%多头超额，Q10为-2.31%）。

## 与传统因子的相关性

部分统计因子与传统因子存在较强相关性：
- CKDP、CKDW因子与动量类因子相关性较强
- CKDP与CKDW因子之间相关性较强
