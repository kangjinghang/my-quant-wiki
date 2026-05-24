---
type: entity
title: 上证50ETF
created: 2025-08-26
updated: 2025-08-26
tags: [ETF, 期权标的, 上证50, VIX]
related: [hu-shen-300-zhi-shu, vix-yu-pcr-dong-tai-guan-xi, shen-wan-hong-yuan-jin-gong]
sources: ["[202508261601]从结构化视角全新打造市场情绪择时模型申万金工量化择时策略研究系列之一.md"]
---
# 上证50ETF

上证50交易型开放式指数证券投资基金，跟踪上证50指数，是中国A股市场最重要的ETF产品之一。

## 在情绪择时中的角色

在[[shen-wan-hong-yuan-jin-gong|申万宏源金工]]的[[jie-gou-hua-qing-xu-ze-shi|结构化情绪择时模型]]中，上证50ETF期权的隐含波动率被用于计算50ETF VIX指数，作为市场情绪度量的重要组成部分。

### VIX计算
选取上证50ETF期权的近月份与次月份最接近平价的看涨期权及看跌期权共八个序列，分别计算其隐含波动率后加权平均，得到50ETF VIX指数。该VIX中枢值在20上下波动。

### 与沪深300 VIX的关系
报告中50ETF VIX与[[hu-shen-300-zhi-shu|沪深300]] VIX的分位数水平等权平均，用于旧版[[qing-xu-wen-du-ji-jiu-ban|情绪温度计]]的构建。