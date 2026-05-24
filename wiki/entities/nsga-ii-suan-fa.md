---
type: entity
title: NSGA-II算法
created: 2024-08-21
updated: 2024-08-21
tags: [遗传算法, 多目标优化, 机器学习, 技术工具]
related: [hua-tai-jin-gong, shuang-mu-biao-yi-chuan-gui-hua-ce-lve, gru]
sources: ["[202408212309]华泰金工指数增强如何受益于行业轮动.md"]
---
# NSGA-II算法

**NSGA-II（Non-dominated Sorting Genetic Algorithm II）**即带精英保留策略的非支配排序遗传算法，是一种经典的多目标优化算法，由Deb等人于2002年提出。

## 在行业轮动中的应用

[[hua-tai-jin-gong|华泰金工]]将NSGA-II应用于[[shuang-mu-biao-yi-chuan-gui-hua-ce-lve|双目标遗传规划策略]]中：

- **双目标设定**：同时以|IC|（信息系数绝对值）和NDCG@k（归一化折损累积增益）为优化目标
- **因子评价**：兼顾单调性（|IC|）和多头组表现（NDCG@k），挖掘出兼具两个特征的行业轮动因子
- **效率提升**：在不增加时间复杂度的前提下，实现了等同于执行数十次单目标遗传规划的效果，大幅提升因子多样性

## 优势

- 能够找到Pareto最优前沿上的多个非劣解
- 精英保留策略确保种群质量不退化
- 拥挤度距离机制维持解的多样性