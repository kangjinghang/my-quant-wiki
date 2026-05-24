---
type: concept
title: 筹码分布
created: 2025-08-31
updated: 2025-08-31
tags: ["技术分析", "筹码理论", "量化方法", "市场微观结构", "量化分析", "筹码", "择时", "量价分析", "行为金融"]
related: ["huo-li-pan-bi-li", "san-jiao-xing-fen-bu-jia-she", "mao-yu-dun-kuang-jia", "dong-tai-can-kao-dian", "chang-duan-qi-xiao-yong-kuang-jia", "fan-zhuan-yin-zi-de-wei-guan-jie-gou", "chu-zhi-xiao-ying", "chou-ma-ji-zhong-du-yin-zi", "chou-ma-huan-shou-yin-zi", "chou-ma-ying-li-yin-zi", "gao-pin-shu-ju-di-pin-yin-zi"]
sources: ["[202103171002", "[202502261541", "[202508311649"]筹码分布因子系统构建.md"]
---
# 筹码分布

## 定义

筹码分布是基于历史成交量与成交价格推算出的"流通股票持仓成本分布"，描述了在不同时点、不同价位上市场投资者的持仓情况。它通过统计市场参与者的持股成本和持仓数量，帮助投资者判断支撑位、压力位以及主力资金动向，属于量价分析的延伸工具。

## 构建方法

筹码分布构建的核心思想是通过历史成交量与价格推算投资者可能的买入成本，并每日进行动态更新。中信建投金工团队基于分钟级量价数据构建筹码分布：

1. 以分钟级成交价格和成交量为基础数据
2. 按价格区间统计历史成交量的分布情况
3. 每日根据当日交易数据动态更新分布
4. 通过换手率衰减机制处理历史筹码的退出

**重要说明：** 筹码分布本质上是对投资者实际持仓成本情况的**近似估计**，而非真实持仓记录。其准确性依赖于模型假设与真实交易行为的吻合程度。

## 理论基础

筹码分布的底层行为金融学理论基础是[[chu-zhi-xiao-ying|处置效应]]——投资者倾向于过早卖出盈利头寸、过度持有亏损头寸。在中国A股市场中，受T+1交易机制和散户主导交易结构的影响，筹码分布所体现的行为偏差更为显著。

## 衍生因子体系

基于筹码分布数据，可构建四大类选股因子：

1. **[[chou-ma-fen-bu-tong-ji-yin-zi|筹码分布统计因子]]** — 分布的统计学特征（峰度、变异系数等）
2. **[[chou-ma-ji-zhong-du-yin-zi|筹码集中度因子]]** — 筹码在价格区间的集中程度（chip_distri系列、ASR系列）
3. **[[chou-ma-huan-shou-yin-zi|筹码换手因子]]** — 换手行为对筹码分布的穿透效应（PTR、PTR_2、BIAS）
4. **[[chou-ma-ying-li-yin-zi|筹码盈利因子]]** — 盈利/亏损筹码比例（TG、TL、TGRatio、TLRatio等）

## 与现有维基概念的关系

筹码分布因子体系是[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频因子]]研究范式的又一实例，与[[cong-ming-qian-yin-zi|聪明钱因子]]、[[apm-yin-zi-mo-xing|APM因子模型]]同属利用分钟级数据构建月度因子的研究路线。不同之处在于，筹码分布从持仓成本和行为偏差角度出发，而非纯粹的价量微观结构视角。
