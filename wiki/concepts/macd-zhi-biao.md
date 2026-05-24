---
type: concept
title: MACD指标
created: 2024-09-21
updated: 2024-09-21
tags: [技术指标, 价格趋势, 经典指标]
related: [vmacd-zhi-biao, vmacd-mtm-zhi-biao]
sources: ["[202409210821]成交量择时指标VMACD_MTM.md"]
---
# MACD指标

MACD（Moving Average Convergence Divergence，移动平均收敛/发散指标）是用于判断价格趋势方向和强弱的经典技术指标。

## 构成要素

- **DIF线**：快速移动平均线（通常12日EMA）与慢速移动平均线（通常26日EMA）之差，反映两者距离
- **DEA线**：DIF线自身的移动平均线（通常9日EMA），用于辅助判断DIF线走势
- **MACD柱**：DIF线与DEA线的差值，反映DIF线上行或下行趋势的强度

## 指标含义

- MACD柱为正（DIF在DEA上方）说明近期DIF处于上行趋势
- MACD数值越大，说明近期价格上行趋势越强

## 择时局限性

一种常见择时思路：MACD由负变正买入，由正变负卖出。但东北金工回测显示该策略在[[hu-shen-300-zhi-shu|沪深300指数]]上效果不佳。核心缺陷在于MACD正负值切换取决于DIF与DEA的交叉点，该交叉相比价格趋势变动存在显著滞后，导致交易信号可能在趋势已形成一段时间后才出现，错过最佳入场或退出时机。

## 衍生指标

- [[vmacd-zhi-biao|VMACD指标]]：将价格数据替换为成交量数据的MACD变体
- [[vmacd-mtm-zhi-biao|VMACD_MTM择时指标]]：基于VMACD动量的改进择时指标，克服了MACD/VMACD正负切换的滞后缺陷