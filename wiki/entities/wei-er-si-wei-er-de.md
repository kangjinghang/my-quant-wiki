---
type: entity
title: 威尔斯·威尔德（Wells Wilder）
created: 2025-08-26
updated: 2026-05-23
tags: [技术分析, RSI, 指标创始人, 技术分析师, 指标发明者]
related: [jie-gou-hua-qing-xu-ze-shi, adx-zhi-biao, ji-shu-da-fen-ti-xi]
sources: ["[202508261601", "[202512300837"]从结构化视角全新打造市场情绪择时模型申万金工量化择时策略研究系列之一.md", "[202512300837]华泰金工A股择时之技术打分体系.md"]
---
# 威尔斯·威尔德（Welles Wilder）

著名技术分析师，多项经典技术指标的发明者，现代技术分析领域的奠基人物之一。其发明的RSI、ADX、ATR等指标至今被广泛使用。

## 主要贡献

### RSI（相对强弱指标）

RSI通过特定时期内股价的变动情况计算市场买卖力量对比，判断股价内部本质强弱、推测价格未来的变动方向。

**计算方法：** 对于两个指数作标准化调整后，计算相较前一天上涨或下跌的绝对数，将N日内所有上涨日的平均增值记为Gain（下跌日视为0），N日内所有下跌日的平均减值记为Loss（上涨日视为0），则：

$$RSI = 100 - \frac{100}{1 + Gain / Loss}$$

### ADX（平均趋向指数）

提出了[[adx-zhi-biao|ADX指标]]（Average Directional Movement Index），通过+DI（正向趋向指标）和-DI（负向趋向指标）衡量趋势强度。

### 其他发明

威尔德还发明了ATR（真实波动幅度）等多项广泛使用的技术分析工具。

## 在量化模型中的应用

### 情绪择时模型

在[[shen-wan-hong-yuan-jin-gong|申万宏源金工]]的[[jie-gou-hua-qing-xu-ze-shi|结构化情绪择时模型]]中，[[hu-shen-300-zhi-shu|沪深300]]的RSI指标被纳入情绪指标体系，用于体现市场多空情绪，与沪深300价格相关系数为0.20。

### 技术打分体系

[[hua-tai-jin-gong|华泰金工]]将ADX指标纳入[[ji-shu-da-fen-ti-xi|技术打分体系]]的趋势维度，作为20日ADX子策略使用。