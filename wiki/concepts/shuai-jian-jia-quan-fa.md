---
type: concept
title: 衰减加权法
created: 2024-06-26
updated: 2024-06-26
tags: [因子构建, 加权方法, 高频因子]
related: [gao-pin-ji-shu-zhi-biao-yin-zi, gao-pin-shu-ju-di-pin-yin-zi]
sources: ["[202406260803]技术指标因子高频化.md"]
---
# 衰减加权法

将日频因子值汇总为月频因子时采用的时间衰减加权方法，是[[gao-pin-ji-shu-zhi-biao-yin-zi|高频技术指标因子]]构建的核心技术环节。

## 方法原理

取过去20个交易日的因子值，按时间远近进行指数衰减加权汇总。核心假设为：离换仓日越远的信息有效性越弱，应赋予较低权重。

具体公式为：

$$Factor_{monthly} = \frac{\sum_{t=1}^{20} w_t \times Factor_{daily,t}}{\sum_{t=1}^{20} w_t}$$

其中权重 $w_t$ 随时间距离递减。

## 应用场景

用于解决高频信息汇总为低频因子时的时效性衰减问题。在[[zhong-xin-jian-tou-jin-gong-ji-ji-jin-yan-jiu-tuan-dui|中信建投金工团队]]的高频技术指标因子研究中，所有日频技术指标因子均通过该方法转化为月频选股因子。

## 与其他高频化方法的比较

在[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频因子]]研究范式中，不同团队采用了不同的低频化方法：
- **衰减加权法**（中信建投）：时间衰减加权，侧重信息时效性
- **聪明度指标S**（[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]）：基于平方根/对数变换的资金识别，侧重区分机构与散户行为
- **日内分时收益拆分**（开源金工[[apm-yin-zi-mo-xing|APM因子]]）：提取日内特定时段的价格行为差异