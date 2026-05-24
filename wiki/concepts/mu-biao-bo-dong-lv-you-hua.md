---
type: concept
title: 目标波动率优化
created: 2025-04-13
updated: 2025-04-13
tags: [组合优化, 风险控制, 固收+]
related: [black-litterman-mo-xing, gu-shou-jia-zhi-neng-ti, pyportfolio-optimization]
sources: ["[202504131421]中金固收智能体1BL模型小模型实践.md"]
---
# 目标波动率优化

## 定义

目标波动率优化（efficient_risk）是以目标波动率为约束、最大化组合预期收益的组合优化方法。在[[zhong-jin-gu-shou|中金固收]]的[[gu-shou-jia-zhi-neng-ti|固收+智能体]]框架中替代传统均值-方差优化，作为BL模型后验收益率的最终优化目标。

## 在固收+中的应用

中金固收对目标波动率优化的实践包括三个层次：

### 基础优化
将BL模型输出的后验收益率向量和协方差矩阵代入优化器，以目标波动率（如3%或5%）为约束最大化收益。

### 约束叠加
在优化器中同时嵌入：
- **仓位约束**（sector constraints）：债券≥80%，权益≤20%
- **换仓约束**：成本项或权重变动阈值

### 杠杆调节
由于仓位约束限制了风险预算的充分利用，在优化输出后进一步按目标波动率缩放仓位：
```python
leverage = np.minimum(target_vol / expected_vol, 1.4)
```

## 回测发现

中金固收的回测显示：不同目标波动下组合基本能够实现波动目标；但由于权益资产长期表现相对偏弱，波动容许度放大并未换来组合收益的同步提高。目标收益若采用纯债收益率加点方式，从历史来看加2-2.5%有效果，更大幅度调整的性价比较低。

## 工具

实现依赖[[pyportfolio-optimization|PyPortfolioOpt]]库的`EfficientFrontier.efficient_risk()`方法。