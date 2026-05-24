---
type: concept
title: "羊群效应指标（CSAD）"
created: 2026-01-20
updated: 2026-01-20
tags: [羊群效应, 行为金融, 市场情绪]
related: [jiao-yi-re-du-jian-kong-ti-xi, yong-ji-du-zhi-biao-zu, shi-chang-zhuang-tai-hua-fen]
sources: ["[202601201310]广发金工交易热度监控体系探讨.md"]
---
# 羊群效应指标（CSAD）

通过收益率绝对偏差与市场收益率的非线性回归捕捉市场参与者行为一致性的指标，属于[[jiao-yi-re-du-jian-kong-ti-xi|交易热度监控体系]]的情绪维度。

## 计算方法

构建如下回归模型：

$$\text{CSAD}_t = \alpha + \gamma_1|R_{m,t}| + \gamma_2 R^2_{m,t} + \epsilon_t$$

其中$\text{CSAD}_t$为当日所有个股收益率与市场收益率绝对偏差的均值，$R_{m,t}$为市场收益率。

## 判读规则

- $\gamma_2$显著为负 → 市场存在明显羊群效应
- 在市场大幅上涨或下跌时，个体收益率离散度不再随市场收益率线性增加，反而收窄
- 羊群效应通常被视为市场情绪极端化和交易拥挤的信号

## 应用场景

在[[jiao-yi-re-du-jian-kong-ti-xi|交易热度监控体系]]中，CSAD指标用于捕捉板块/市场级别的情绪极端化，可辅助判断趋势是否接近反转。