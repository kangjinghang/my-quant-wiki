---
type: concept
title: 逐笔数据
created: 2024-09-03
updated: 2024-09-03
tags: [数据源, 微观结构, 高频数据]
related: [gao-pin-shu-ju-di-pin-yin-zi, afh-yin-zi, afh-smart-yin-zi, zhu-bi-cheng-jiao-jin-e-fen-bu]
sources: ["[202409030800]招商定量深度报告巡礼之十基于逐笔数据的AFH改进因子.md"]
---
# 逐笔数据

## 定义

逐笔数据（Tick-by-Tick Data / Transaction-level Data）是记录每一笔成交交易的详细数据，包含成交时间、成交价格、成交数量、买卖方向（主动买入/主动卖出）等信息。是[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频因子]]研究范式的核心数据基础。

## 在本维基中的应用

### 开源金工的应用
- [[zhu-bi-cheng-jiao-jin-e-fen-bu|逐笔成交金额分布]]：揭示A股逐笔成交金额呈金字塔分布，中位数仅0.8万元。
- [[cong-ming-qian-yin-zi|聪明钱因子]]：基于分钟级行情数据识别机构交易行为。
- [[zhu-dong-mai-mai-yin-zi|主动买卖因子]]：区分主动买入和主动卖出。

### 招商定量的应用
- [[afh-yin-zi|AFH因子]]及[[afh-smart-yin-zi|AFH_Smart因子]]：利用逐笔数据实现以下精细化分析：
  - 区分主动/被动买入
  - 区分大单/小单
  - 识别每笔交易的日内买入价格（构建[[fan-xiang-jiao-yi-te-zheng|反向交易系数]]）
  - 计算买入当日的收盘浮盈状态
  - 追踪历史筹码的[[chou-ma-ying-kui-zhuang-tai|盈亏状态]]

## 数据价值

逐笔数据相对于常规行情数据（如日K线、分钟K线）蕴含更丰富的交易行为信息，能够：
- 精确识别买卖方向和主动/被动行为
- 追踪单笔交易的成本基础
- 分析投资者的微观交易行为模式