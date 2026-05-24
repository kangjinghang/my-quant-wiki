---
type: concept
title: Level 2逐笔订单数据
created: 2024-09-18
updated: 2024-09-18
tags: [高频数据, Level2, 逐笔订单, 数据源]
related: [gao-pin-shu-ju-di-pin-yin-zi, chang-duan-dan-yin-zi, ding-dan-wei-du-jie-gou, fan-zhuan-yin-zi-de-wei-guan-jie-gou]
sources: ["[202409180758]广发金工2024精选深度报告系列之十一订单维度解耦的22个长短单因子.md"]
---
# Level 2逐笔订单数据

## 定义

**Level 2逐笔订单数据**是证券交易所提供的最精细级别行情数据，包含当日交易时段中集合竞价和连续竞价阶段的每一笔订单数据，是所有行情数据的根源。不同频率的快照数据均由逐笔订单数据聚合而成。

## 数据结构

与Level 1数据（3秒一笔快照）相比，Level 2数据包含：

**丰富的快照数据**：10档申买申卖价/量、最优买卖价前50笔委托、买卖委托价位数、买卖撤单信息等

**逐笔订单（Tick）数据**（Level 1中不包含）：
- 精确到毫秒的订单时间戳
- 逐笔序号
- 频道代码
- 价格、数量、金额
- 买入卖出订单号
- 订单类别

## 在因子研究中的应用

Level 2逐笔订单数据是[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频因子]]范式的核心数据基础。目前已有的研究路径包括：

1. **订单大小维度**：[[guang-fa-jin-gong|广发金工]]系列一——多维度解耦的94个大小单因子
2. **订单时间维度**：广发金工系列二——[[ding-dan-wei-du-jie-gou|订单维度解耦]]的22个[[chang-duan-dan-yin-zi|长短单因子]]
3. **逐笔金额维度**：[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]的[[zhu-bi-cheng-jiao-jin-e-fen-bu|逐笔成交金额分布]]研究
4. **分钟级行情**：开源金工的[[cong-ming-qian-yin-zi|聪明钱因子]]、[[apm-yin-zi-mo-xing|APM因子模型]]

## 研究意义

从Level 1快照数据向Level 2逐笔数据的深入挖掘，代表了量化选股因子研究从低频信息向高频信息的前沿趋势。逐笔数据中蕴含的微观交易行为信息（如订单完成时间、买卖方向、委托拆分模式等）能够揭示传统快照数据无法捕获的市场规律。