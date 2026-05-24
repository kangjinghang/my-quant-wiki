---
type: concept
title: "Pastor-Stambaugh流动性指标"
created: 2026-01-20
updated: 2026-01-20
tags: [流动性, 微观结构, 经典指标]
related: [jiao-yi-re-du-jian-kong-ti-xi, amihud-fei-liu-dong-xing-zhi-biao]
sources: ["[202601201310]广发金工交易热度监控体系探讨.md"]
---
# Pastor-Stambaugh流动性指标

由Pástor & Stambaugh（2003）提出的流动性度量指标，基于资产收益率反转特征来度量流动性。

## 计算方法

通过以下回归模型提取流动性代理变量γ：

$$r^{e}_{i,d+1} = \theta_i + \gamma_i \cdot \text{sign}(r^{e}_{i,d}) \cdot v_{i,d} + \epsilon_{i,d+1}$$

其中$r^{e}_{i,d}$为证券i在第d日的超额收益率，$v_{i,d}$为成交额，$\gamma_i$为流动性代理变量。

## 经济学含义

- 核心思想：流动性越差的资产，其超额收益在下一个交易日越容易发生反转
- 回归系数$\gamma_i$显著为负 → 证券在区间内流动性较差
- 与[[amihud-fei-liu-dong-xing-zhi-biao|Amihud指标]]从不同角度衡量流动性

## 应用场景

在[[jiao-yi-re-du-jian-kong-ti-xi|交易热度监控体系]]中，Pastor-Stambaugh指标作为纵向流动性监控的补充维度，与Amihud指标和换手率共同构建流动性画像。