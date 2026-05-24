---
type: entity
title: IOPV（基金份额参考净值）
created: 2024-06-07
updated: 2024-06-07
tags: [指标, ETF, 盘中估值, 基金净值]
related: [etf-jiao-yi-suo-jiao-yi-ji-jin, zhe-yi-jia-shui-ping, etf-zong-he-ping-jia-fang-fa]
sources: ["[202406071642]基于跟踪偏离度折溢价和流动性的ETF综合评价方法.md"]
---
# IOPV（基金份额参考净值）

IOPV（Indicative Optimized Portfolio Value，基金份额参考净值）是ETF盘中交易时用于估算基金实时净值的参考指标，是ETF折溢价计算的公认基准。

## 定义与计算

IOPV根据ETF持仓组合中各成分股的实时价格，按照基金持仓比例和现金部分进行综合计算，每15秒更新一次，为投资者提供ETF盘中价值的实时参考。

## 与折溢价的关系

当ETF二级市场交易价格高于IOPV时称为"溢价"，低于IOPV时称为"折价"。[[zhe-yi-jia-shui-ping|溢价率]]的计算公式为：

> 溢价率 = (ETF二级市场成交价 − IOPV) / IOPV

收盘后溢价率则以单位净值替代IOPV进行计算。

## 在ETF评价中的应用

在[[etf-zong-he-ping-jia-fang-fa|ETF综合评价方法]]中，IOPV是计算折溢价水平的基础参考值，折溢价的日内变化直接影响投资者的[[shi-ji-pian-li-du|实际偏离度]]。
