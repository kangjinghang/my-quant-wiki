---
type: concept
title: Donchian通道
created: 2022-10-28
updated: 2022-10-28
tags: [通道技术, 技术分析, 直接法, 趋势跟踪]
related: [tong-dao-ji-shu, zhi-jie-fa-yu-jian-jie-fa, bollinger-dai]
sources: ["[202210281436]国君配置通道技术之历史沿革直接法vs间接法通道技术面面观系列之01.md"]
---
# Donchian通道

Donchian通道是1960年代由Richard Donchian提出的[[tong-dao-ji-shu|通道技术]]，是[[zhi-jie-fa-yu-jian-jie-fa|直接法]]通道的典型代表。

## 历史背景

Donchian最初提出了著名的"四周规则"（Four-Week Rule）：投资者应该在4周高点新高时买入，在4周低点新低时卖出。将时间周期从4周替换为某个自然数N，对应规则产生的包络即为Donchian通道。

## 公式

```
上界 = max(High, N)  — 过去N个周期的最高价
下界 = min(Low, N)   — 过去N个周期的最低价
```

Donchian通道不依赖价格中枢，直接通过原始最高/最低价数据生成上下界，属于典型的直接法构造。

## 特点与局限

- **简单直观**：公式极为简洁，计算成本低
- **趋势跟踪基石**：Donchian通道是海龟交易法（Turtle Trading）等经典趋势跟踪系统的核心组件，在CTA策略领域应用极广
- **间接法转换**：可通过取上下界均值作为价格中枢，转化为间接法表示

## 在本维基中的定位

Donchian通道作为直接法的代表，与[[bollinger-dai|Bollinger带]]（间接法代表）形成对比，共同构成了[[zhi-jie-fa-yu-jian-jie-fa|直接法与间接法]]分类框架的两个典型实例。