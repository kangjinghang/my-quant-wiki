---
type: concept
title: 协偏度（Coskewness）
created: 2024-03-12
updated: 2024-03-12
tags: [高阶矩, 统计量, 风险因子, 三阶矩]
related: [xie-pian-du-yin-zi, xie-pian-du-yi-jia, xie-gao-jie-ju, shang-xing-xie-pian-du-yin-zi, xia-xing-xie-pian-du-yin-zi, can-yu-bo-dong-lv]
sources: ["[202403121052]股票收益的协偏度因子因子选股系列之八.md"]
---
# 协偏度（Coskewness）

## 定义

协偏度是衡量两个或多个资产收益分布偏斜方向和程度关联性的三阶矩统计量。它反映了个股收益与市场收益之间的非线性关系，具体刻画个股收益相对于市场极端波动的敏感度。

## 计算方式

在金融应用中，个股X相对于市场Y的协偏度计算公式为：

$$CSK = E\left[\left(\frac{X - \mu_X}{\sigma_X}\right)^2 \cdot \frac{Y - \mu_Y}{\sigma_Y}\right]$$

该公式衡量的是个股收益对市场收益极端波动的敏感性。

## 经济学含义

- **正协偏度**：当市场表现好时，个股倾向于表现更好（或市场差时表现不那么差）
- **负协偏度**：当市场表现好时，个股倾向于表现较差（或市场差时表现得更差）

协偏度不同于个股收益偏度：偏度关注个股自身收益分布形态，而协偏度关注个股收益如何相对于市场收益进行偏斜。

## 理论基础

Harvey和Siddique（2000）将协偏度引入资产定价框架，提出高阶矩CAPM模型。Kraus和Litzenberger（1976）的研究认为，由于投资者偏好正偏、厌恶负偏，低协偏度股票应获得更高预期回报，形成[[xie-pian-du-yi-jia|协偏度溢价]]。

## 在A股的实证

详见[[xie-pian-du-yin-zi|协偏度因子]]页面。