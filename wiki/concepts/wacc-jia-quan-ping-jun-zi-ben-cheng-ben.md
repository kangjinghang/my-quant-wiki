---
type: concept
title: "WACC（加权平均资本成本）"
created: 2024-11-11
updated: 2024-11-11
tags: [财务指标, 资本成本, 估值]
related: [roic-tou-ru-zi-ben-hui-bao-lv, roic-wacc-cha-zhi, wacc-gu-quan-cheng-ben-san-yuan-qu-gao-fa]
sources: ["[202411111145]预期外ROICWACC回报因子及相关测试.md"]
---
# WACC（加权平均资本成本）

## 定义

WACC（Weighted Average Cost of Capital）即加权平均资本成本，用于评估公司或项目的资本要求回报率，同时也是未来现金流折现率。公式为：

> WACC = Wd × Rd × (1 - tax) + We × Re

其中：
- Wd：资本结构中债务比例
- We：资本结构中股权部分比例（普通股）
- Rd：债务资本成本
- Re：股权资本成本
- tax：税率

## 计算细节（东北金工规范）

### 债权成本Rd的处理
- 早期利息支出未单独列出，财务费用包含利息支出和收入，无法推导实际债权成本
- 缺失值解决方案：使用企业加权平均贷款利率替代
- 存在利息支出的标的：Rd = 当季度利息 / 期初期末有息负债均值后年化
- 对支出期限问题导致的奇异值作最大值限定

### 股权成本Re的处理
采用[[wacc-gu-quan-cheng-ben-san-yuan-qu-gao-fa|三源取高法]]，详见专条。

### 资本结构权重We
- 通常定义为市值，但考虑与ROIC的投入资本对应及市值变化快的问题
- 使用账面价值（股东权益 / (股东权益 + 有息负债)）代表

## 应用

WACC通常不单独作为选股指标，而是与[[roic-tou-ru-zi-ben-hui-bao-lv|ROIC]]共同构成[[roic-wacc-cha-zhi|ROIC-WACC差值]]，用于衡量企业价值创造能力。