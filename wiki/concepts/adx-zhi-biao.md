---
type: concept
title: ADX指标
created: 2025-12-30
updated: 2025-12-30
tags: [技术指标, 趋势分析, ADX]
related: [ji-shu-da-fen-ti-xi, shi-chang-zhuang-tai-wu-wei-du, wei-er-si-wei-er-de]
sources: ["[202512300837]华泰金工A股择时之技术打分体系.md"]
---
# ADX指标

ADX（Average Directional Movement Index，平均趋向指数）是由[[wei-er-si-wei-er-de|威尔斯·威尔德]]（Welles Wilder）提出的技术指标，用于衡量趋势强度但不体现方向。

## 指标构成

ADX指标包含三条线：

1. **+DI（Positive Directional Indicator）**：衡量过去一段时间内上行趋势强度
2. **-DI（Negative Directional Indicator）**：衡量过去一段时间内下行趋势强度
3. **ADX**：+DI和-DI共同决定趋向指数DX，ADX为DX的移动平均

## 核心特点

- ADX**只刻画趋势的强度，不体现方向**——高ADX意味着强趋势（无论涨跌），低ADX意味着弱趋势或震荡
- 使用时可进一步构建**正向ADX**和**负向ADX**，以明确当前趋势方向
- 适用周期通常取20日

## 在技术打分体系中的应用

在[[hua-tai-jin-gong|华泰金工]]的[[ji-shu-da-fen-ti-xi|技术打分体系]]中，20日ADX作为[[shi-chang-zhuang-tai-wu-wei-du|趋势维度]]的核心子指标入选。策略构建上采用趋势跟踪策略：趋势强度升高则买入，减缓则卖出。

ADX的优势在于能过滤震荡行情——当ADX较低时市场缺乏明确趋势，此时趋势跟踪策略容易产生虚假信号。