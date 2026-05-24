---
type: entity
title: PyPortfolioOpt
created: 2025-04-13
updated: 2025-04-13
tags: [Python库, 组合优化, 开源工具]
related: [black-litterman-mo-xing, mu-biao-bo-dong-lv-you-hua, xie-fang-cha-ju-zhen-shou-suo-gu-ji, python-bian-cheng-yu-yan]
sources: ["[202504131421]中金固收智能体1BL模型小模型实践.md"]
---
# PyPortfolioOpt

## 简介

PyPortfolioOpt是Python开源组合优化库，提供包括均值-方差优化、[[black-litterman-mo-xing|Black-Litterman模型]]、[[mu-biao-bo-dong-lv-you-hua|目标波动率优化]]等多种组合优化方法的实现。在[[zhong-jin-gu-shou|中金固收]]的[[gu-shou-jia-zhi-neng-ti|固收+智能体]]框架中作为核心工具库。

## 在固收+智能体中的应用

中金固收广泛使用了PyPortfolioOpt的以下功能：

- **EfficientFrontier**：组合优化核心类，支持`max_quadratic_utility`（效用最大化）、`efficient_risk`（目标波动率优化）等方法
- **BlackLittermanModel**：BL模型实现，支持Idzorek方法的置信度设定
- **CovarianceShrinkage**：[[xie-fang-cha-ju-zhen-shou-suo-gu-ji|协方差矩阵收缩估计]]，支持Ledoit-Wolf方法（恒定相关目标）
- **sector constraints**：资产分类仓位约束（`add_sector_constraints`）
- **自定义目标函数**：通过`add_objective`加入换仓成本项

## 关键代码示例

```python
from pypfopt import BlackLittermanModel, EfficientFrontier
from pypfopt.risk_models import CovarianceShrinkage

# BL模型
bl = BlackLittermanModel(cov_matrix, pi=prior, absolute_views=viewdict,
                         omega='idzorek', view_confidences=confidence_level)

# 组合优化
ef = EfficientFrontier(prior, cov_matrix, weight_bounds=(0, 1))
ef.add_sector_constraints(sector_mapper, sector_lower, sector_upper)
weights = ef.efficient_risk(0.03)
```