---
type: concept
title: GARCH模型
created: 2022-10-16
updated: 2022-10-16
tags: [波动率, 计量经济学, 时间序列]
related: [yu-qi-te-zhi-bo-dong-lv, yong-ji-du]
sources: ["[202210162042]如何更有效地刻画行业拥挤度.md"]
---
# GARCH模型

## 定义

广义自回归条件异方差模型（Generalized Autoregressive Conditional Heteroskedasticity），用于刻画金融时间序列波动率聚类现象的计量经济学方法。由Bollerslev于1986年提出，是ARCH模型的推广。

## 在拥挤度研究中的应用

在招商定量任瞳团队的[[yong-ji-du|拥挤度]]研究中，GARCH模型被用于从Fama-French因子回归的残差（特质收益率）中预测下一期的条件波动率，从而构建[[yu-qi-te-zhi-bo-dong-lv|预期特质波动率]]指标。

使用前提：需对特质收益率时间序列进行ADF平稳性检验。实证显示，2010年以来每个截面上90%以上个股能通过1%显著性检验，95%以上通过10%显著性检验，且通过率随时间样本增加而上升。

## 核心思想

GARCH模型假设当前条件方差不仅依赖于过去的扰动项（ARCH效应），还依赖于过去的条件方差本身，从而更有效地刻画波动率的持续性和聚类特征。

## 局限性

本文中GARCH模型的具体参数设定（阶数、分布假设等）和估计窗口未完全公开，研究团队表示"具体构建方法欢迎联系我们团队"，可复现性受限。