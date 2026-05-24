---
type: concept
title: 算法交易
created: 2021-11-11
updated: 2021-11-11
tags: [算法交易, VWAP, 高频交易, 订单执行]
related: [tca-jiao-yi-cheng-ben-fen-xi, short-alpha, ri-nei-jiao-yi-t0, zhang-hong-qing, li-hai-hong-jin-ke-ji]
sources: ["[202111111321]张红庆高频交易成交数据的挖掘与基于机器学习的策略优化.md"]
---
# 算法交易

## 定义

算法交易（Algorithmic Trading）是指通过计算机程序自动化执行大额母单的拆分与委托放置策略，核心目标是在追踪基准价格的同时最小化交易成本和市场冲击。在本文语境中，[[zhang-hong-qing|张红庆]]将其与日内交易并列为高频金工的两大核心应用场景，形象比喻为"盾"——全天候产生效率。

## VWAP算法三阶段演进框架

[[zhang-hong-qing|张红庆]]提出了VWAP（成交量加权平均价）算法的能力阶梯分类：

### H-VWAP（Historical VWAP）

- **原理**：基于过去20天各时间bin的成交量或成交量占比均值进行委托权重分配
- **局限**：长期统计一定会输给VWAP基准
- **改进方向**：IT基础设施优化，降低tick-to-order延迟，增加本方价成交占比

### D-VWAP（Dynamic VWAP）

- **原理**：引入未来成交量预测，动态调整委托权重
- **评价**：以MAPE（平均绝对百分比误差）衡量预测精度，MAPE越小执行绩效越接近VWAP基准

### A-VWAP（Active/Alpha VWAP）

- **原理**：在D-VWAP基础上叠加价格方向预测（[[short-alpha|Short Alpha]]），根据方向判断动态加减权重
- **逻辑**：买入且判断市场上涨→加weight；卖出且判断市场上涨→减weight
- **绩效**：每3秒（1个快照）给方向判断，n=30时可获**14bps超额收益**
- **核心能力**：Short Alpha的准确度直接决定A-VWAP效果

## 绩效评价体系

算法交易的绩效评价采用[[tca-jiao-yi-cheng-ben-fen-xi|TCA（交易成本分析）]]框架，与日内交易的[[ri-nei-jiao-yi-t0|KPA]]框架形成互补。核心观点是：TCA的优劣不能仅看子单冲击成本，更重要的是"权重+方向"Decision Making的正确率（需加权计算，类似选择题vs计算题的权重差异）。

## 矛与盾关系

[[zhang-hong-qing|张红庆]]提出算法交易（盾）与[[ri-nei-jiao-yi-t0|日内交易]]（矛）不矛盾：日内交易每只票每日出手仅20-30次，而算法交易在4小时×3600秒÷3的范围内全天候发挥效用。