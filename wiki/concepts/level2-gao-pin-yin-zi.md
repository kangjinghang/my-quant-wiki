---
type: concept
title: Level2高频因子
created: 2025-01-14
updated: 2025-01-14
tags: [高频数据, 因子, Level2, 订单流, 微观结构]
related: [gao-pin-shu-ju-di-pin-yin-zi, zhu-dong-mai-mai-yin-zi, cong-ming-qian-yin-zi, xuan-gu-yin-zi-dao-etf-ying-she, etf-lun-dong-ce-lue]
sources: ["[202501141252]广发金工基于Level2因子的ETF轮动策略.md"]
---
# Level2高频因子

## 定义

Level2高频因子是基于交易所Level2行情数据中的逐笔订单（Tick）数据构建的量化选股因子。区别于3秒快照的Level1数据，Level2数据包含精确到毫秒的逐笔订单信息，是一切行情数据的根源。

## 数据基础

Level2数据相较于Level1数据的优势：

| 维度 | Level1 | Level2 |
|------|--------|--------|
| 更新频率 | 3秒快照 | 毫秒级逐笔 |
| 买卖盘口 | 5档 | 10档 |
| 订单数据 | 无 | 逐笔订单（Tick） |
| 委托明细 | 无 | 最优价位前50笔委托 |
| 撤单信息 | 无 | 包含 |

逐笔订单数据的关键字段包括：订单时间（毫秒级）、逐笔序号、频道代码、价格、数量、金额、买卖方向、订单类别等。

## 因子体系

[[guang-fa-zheng-quan-jin-gong-tuan-dui|广发金工]]采用"多维度解耦"方法论，系统构建了三大因子族：

### 大小单因子（94个）

从"订单金额大小"角度对所有交易订单进行分类和解耦，构建如bigbuy（大单买入）、bigsell（大单卖出）等因子。在选股维度，多个因子Rank IC均值大于8%，部分超过10%。

### 长短单因子（22个）

从"订单成交完成时长"角度进行解耦分析，构建如longbuy（长单买入）、shortsell（短单卖出）等因子。

### 碰撞因子（241个）

大小单与长短单的交叉组合，如bigbuy_shortbuy_bigsell_shortsell等。

## ETF维度的因子表现

在ETF轮动应用中，因子表现出以下特征：

- **月频显著优于周频**：月频IC最高约6.7%，周频仅约3.4%
- **月频绩优组合**：bigbuy_bigsell Top5年化16.8%，bigbuy_shortbuy_bigsell_shortsell Top5年化19.6%
- **分组单调性不足**：多头端Alpha突出，但中间分组区分度不明显
- **ETF维度因子内部相关性高于股票维度**：因标的数量更少

## 与其他因子的关系

Level2因子属于[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频因子]]研究范式的典型案例。与[[zhu-dong-mai-mai-yin-zi|主动买卖因子]]在概念上相近（均基于订单流方向性信息），但广发金工从"大小单"和"长短单"维度解耦，方法论与开源金工的[[yin-zi-qie-ge-lun|因子切割论]]精神一致。

Level2因子与[[fimage-yin-zi|fimage因子]]（CNN图像因子）相关性较低，两者合成后能产生边际提升。但Level2因子内部因相关性过高，合成效果不佳。

## 研究系列

广发金工"海量Level2数据因子挖掘"系列报告：
1. 《多维度解耦的94个大小单因子》
2. 《订单维度解耦的22个长短单因子》
3. 《大小单与长短单的241个碰撞火花》
4. 《基于Level2因子的ETF轮动策略》

## 局限性

- 因子分组单调性不足，策略主要依赖多头端Alpha
- ETF标的池较小，过拟合风险需警惕
- 未充分考虑交易成本和滑点影响