---
type: concept
title: EWMA指数加权移动平均法
created: 2020-06-12
updated: 2020-06-12
tags: [因子合成, 加权方法, 技术分析, 统计方法]
related: [wei-pan-cheng-jiao-e-zhan-bi-yin-zi, gao-pin-shu-ju-di-pin-yin-zi]
sources: ["[202006121707]华安金工高频视角下成交额蕴藏的Alpha市场微观结构剖析之七.md"]
---
# EWMA指数加权移动平均法

## 定义

EWMA（Exponentially Weighted Moving Average，指数加权移动平均法）是一种对时间序列数据进行加权平均的方法，其核心特征是对近期数据赋予更高的权重，远期数据权重按指数速度衰减。

## 在因子合成中的应用

在[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频因子]]的研究范式中，需要将日度高频因子合成为月度选股因子。EWMA法在月末回溯d天时，越靠近月末的日度因子值所占权重越高。

### 相比简单移动平均法（MA）的优势

以[[wei-pan-cheng-jiao-e-zhan-bi-yin-zi|APL_20因子]]为例，EWMA法相比MA法在因子表现上整体更优：
- IC均值更高（达到-0.054）
- 年化ICIR更高（超过5）
- 更及时地反映近期交易行为的变化

### 最优参数

在APL_20因子的应用中，回溯天数取15日时表现最优，且对回溯天数（15~20日）不敏感，结果稳健。

## 一般形式

$$\text{EWMA}_t = \lambda \cdot X_t + (1-\lambda) \cdot \text{EWMA}_{t-1}$$

其中$\lambda$为衰减因子（smoothing parameter），决定了权重衰减的速度。$\lambda$越接近1，对近期数据的响应越灵敏。