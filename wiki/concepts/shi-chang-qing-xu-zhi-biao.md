---
type: concept
title: 市场情绪指标
created: 2025-04-13
updated: 2025-04-13
tags: [情绪指标, 择时, 特征工程]
related: [gu-shou-jia-zhi-neng-ti, gradient-boosting-regressor]
sources: ["[202504131421]中金固收智能体1BL模型小模型实践.md"]
---
# 市场情绪指标

## 定义

市场情绪指标是基于全A换手率与超买个券比例构建的股票择时指标，在[[zhong-jin-gu-shou|中金固收]]的[[gu-shou-jia-zhi-neng-ti|固收+智能体]]框架中作为股票资产的特征增强变量。

## 应用

在基础[[gradient-boosting-regressor|GBR模型]]的9因子（6动量+3波动率）之上，加入市场情绪指标以提升对股票资产未来21日收益率的预测效果。回测显示增强版组合累计表现优于基础版。