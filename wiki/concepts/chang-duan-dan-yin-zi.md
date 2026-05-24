---
type: concept
title: 长短单因子
created: 2024-09-18
updated: 2024-09-18
tags: [量化因子, 订单流, Level2, 广发金工]
related: [level-2-zhu-bi-ding-dan-shu-ju, ding-dan-wei-du-jie-gou, gao-pin-shu-ju-di-pin-yin-zi, zhu-dong-mai-mai-yin-zi, yin-zi-qie-ge-lun]
sources: ["[202409180758]广发金工2024精选深度报告系列之十一订单维度解耦的22个长短单因子.md"]
---
# 长短单因子

## 定义

**长短单因子**是基于Level 2逐笔订单中委托订单的成交完成时间构建的选股因子系列。核心逻辑是：同一笔委托在订单撮合过程中可能被拆解为多个成交订单，这些子订单的完成时间分布反映了不同的交易行为特征。

## 构建方法

### 长短单划分
- 以订单号为单位，统计每个买入/卖出订单号从首笔成交到末笔成交的实际完成时长
- 以"均值+N倍标准差"作为长单阈值，剩余为短单
- N取值：1.0（约15.8%长单）、1.5（约6.7%长单）、2.0（约2.3%长单）

### 基础因子（9个）
- 长买单占比因子：LongBuy_1p0、LongBuy_1p5、LongBuy_2p0
- 长卖单占比因子：LongSell_1p0、LongSell_1p5、LongSell_2p0
- 长买长卖单占比因子：LongBuySell_1p0、LongBuySell_1p5、LongBuySell_2p0

### 解耦因子（12个）
通过[[ding-dan-wei-du-jie-gou|订单维度解耦]]，将买卖方向与长短属性交叉组合：
- LongBuy_LongSell、LongBuy_ShortSell
- ShortBuy_LongSell、ShortBuy_ShortSell
- 各4组×3个阈值=12个因子

**最优因子**：ShortBuy_ShortSell_1p0，RankIC绝对值最高，多空年化收益54.85%（5日换仓）

## 实证表现

在2021-2023年全市场回测中，精选组合表现：
- Top-150组合年化收益率21.41%，夏普比率1.31
- 同期[[zhong-zheng-quan-zhi-zhi-shu|中证全指]]年化收益率-8.50%

因子效果在不同板块存在明显差异：全市场≈创业板 > 中证1000 > 中证500 > 沪深300，大市值板块效果显著弱于小票。

## 与相关因子的关系

- **大小单因子**（广发金工系列一）：从订单金额维度构建，与本因子从时间维度构建形成互补
- **[[zhu-dong-mai-mai-yin-zi|主动买卖因子]]**（开源金工）：同为订单流因子，但侧重主动/被动方向
- **[[cong-ming-qian-yin-zi|聪明钱因子]]**：同属[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频因子]]范式

## 局限性

1. 回测期较短（仅2021-2023三年），且可能受微盘股强势期影响
2. 大市值板块效果衰减明显（沪深300夏普仅0.35）
3. 22个因子参数空间较大，存在数据挖掘风险
4. 与大小单因子的信息增量未经验证