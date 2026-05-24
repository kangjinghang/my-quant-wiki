---
type: concept
title: Delta中性对冲
created: 2020-02-28
updated: 2020-02-28
tags: [期权, 对冲, Delta中性, 风险管理]
related: [bo-dong-lv-jiao-yi-ce-lve, bo-dong-lv-zi-chan, 50etf-qi-quan]
sources: ["[202002280907]微观资产配置系列波动率资产的三种设计思路及配置价值.md"]
---
# Delta中性对冲

## 定义

通过构建投资组合使整体Delta值接近于零，从而消除标的资产价格方向变动对组合价值的影响，仅保留波动率相关收益（Gamma和Vega）。

## 核心原理

组合收益 = Delta收益 + Gamma收益 + Vega收益 + Theta收益

通过[[delta-zhong-xing-dui-chong|Delta中性对冲]]，将Delta收益项消除，保留纯粹的波动率相关收益：

> 组合收益 ≈ Gamma收益 + Vega收益 + Theta收益

## 实现方式

### 期权组合方式

- **Straddle/Strangle组合**：通过调整认购和认沽期权的相对比例实现Delta中性
- **Butterfly组合**：通过多头和空头期权的自然组合实现近Delta中性
- **风险逆转组合**：配合现货多头/空头实现Delta中性

### 换仓触发条件

当以下条件发生时重新调整组合：
1. 认购认沽期权Delta绝对值差异大于50%
2. 组合整体Delta暴露超过5%

## 局限性

- **动态对冲不完美**：短期标的大幅波动时，Delta中性可能被打破，导致部分方向性风险暴露。
- **实现限制**：在国内市场融券困难的情况下，持有现货空头以实现Delta中性的操作受限。