---
type: concept
title: VMACD指标
created: 2024-09-21
updated: 2024-09-21
tags: [成交量, 技术指标, MACD变体]
related: [macd-zhi-biao, vmacd-mtm-zhi-biao, jia-liang-gong-zhen-zhi-biao]
sources: ["[202409210821]成交量择时指标VMACD_MTM.md"]
---
# VMACD指标

VMACD（Volume Moving Average Convergence Divergence）是将经典[[macd-zhi-biao|MACD指标]]计算过程中的收盘价数据替换为每日成交量数据得到的成交量趋势指标。除所使用的数据不同外，其计算过程与MACD指标完全相同。

## 计算方法

使用默认参数(12, 26, 9)：
1. 计算成交量的12日指数移动平均（快线EMA12）
2. 计算成交量的26日指数移动平均（慢线EMA26）
3. DIF = EMA12 - EMA26
4. DEA = DIF的9日指数移动平均
5. VMACD = DIF - DEA

## 指标含义

VMACD反映近期成交量变化趋势的方向和强弱：
- VMACD正向越大，说明近期成交量释放强度较大
- VMACD差分值（VMACD_diff）反映每日VMACD的边际增减情况

## 择时效果

直接使用VMACD正负值切换进行择时（正值持仓、负值空仓）的效果虽较[[macd-zhi-biao|MACD]]有稍许提升，但择时收益率与稳定性仍不能令人满意。这一缺陷促使了[[vmacd-mtm-zhi-biao|VMACD_MTM]]指标的诞生——后者通过累加VMACD差分值的动量方式显著提升了择时效果。