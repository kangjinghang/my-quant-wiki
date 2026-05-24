---
type: concept
title: 因子相关性分析
created: 2024-06-26
updated: 2024-06-26
tags: [因子分析, 相关性, 多因子模型]
related: [gao-pin-ji-shu-zhi-biao-yin-zi, yin-zi-qie-ge-lun, gu-zhi-yin-zi-ep-bp]
sources: ["[202406260803]技术指标因子高频化.md"]
---
# 因子相关性分析

将新构建因子与已有常规因子进行相关性检验，评估其作为增量Alpha来源的潜力的分析方法。

## 在高频技术指标因子研究中的应用

[[zhong-xin-jian-tou-jin-gong-ji-ji-jin-yan-jiu-tuan-dui|中信建投金工团队]]将各类高频技术指标因子与以下常规因子进行了相关性检验：
- **Momentum_1m**：1个月动量因子
- **TurnoverAvg1M**：1个月平均换手率因子
- **Volatility1M/3M/6M**：不同期限波动率因子

## 主要发现

### 低相关因子
反趋向指标（BIAS、CCI、RSI）与常规因子整体相关性较低，具有较好的增量价值。

### 较高相关因子
部分高频技术指标因子与常规因子存在较高相关性：
- **MTM_ma** 与 Momentum_1m 相关性较高
- **Elder** 与 TurnoverAvg1M、Volatility系列相关性较高
- **CMO、Coppock** 与 Momentum_1m 相关性较高
- **SRMI** 与 TurnoverAvg1M、Volatility系列相关性较高
- **ADTM** 与 Volatility1M、Volatility3M 相关性较高
- **Money_Flow** 与 TurnoverAvg1M 相关性较高

## 注意事项

报告整体声称"高频技术指标因子与常规因子相关性较低"，但具体相关性矩阵显示多个因子与常规因子存在较高相关。在使用这些因子构建多因子模型时，需逐一审视相关性数据而非简单采纳"低相关"的笼统结论。