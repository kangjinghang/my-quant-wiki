---
type: concept
title: 报价订单缺口（RMOI/OI）
created: 2023-10-09
updated: 2023-10-09
tags: [订单流, 流动性, 微观结构, 度量指标]
related: [ri-ye-shou-yi-cha-xing-cheng-ji-zhi, yi-zhi-xing-tao-li-zhe-kuang-jia, min-jie-tao-li-zhe, zhu-dong-mai-mai-yin-zi]
sources: ["[202310091059]国君配置金工日夜收益差的形成机制学术纵横系列之五十二.md"]
---
# 报价订单缺口（RMOI/OI）

## 定义

度量市场流动性供给的订单流指标。分为两种：

- **RMOI（Recommended Market Order Imbalance）：** 通过Boehmer et al. (2012)算法计算的报价订单缺口，作为[[min-jie-tao-li-zhe|敏捷套利者]]流动性供给的代理变量
- **OI（Order Imbalance）：** 通过Lee and Ready (1991)算法计算的报价订单缺口，作为总体流动性供给的度量

## 在日夜收益差研究中的应用

RMOI是[[ri-ye-shou-yi-cha-xing-cheng-ji-zhi|日夜收益差形成机制]]研究中的核心度量变量：

1. **Open RMOI：** 开盘时段（9:30-10:00）的RMOI，代表敏捷套利者的流动性供给量
2. **方向持续性：** NMD-MVE组合的RMOI在一天内保持相同方向（不反转），推翻了传统订单冲击理论
3. **可预测性：** 36个自相关系数中29个显著为正，开盘RMOI对后续时段有正向预测力
4. **规模占比：** RMOI约占总OI的四分之一至三分之一

## 两阶段回归中的角色

在[[liang-jie-duan-hui-gui|两阶段回归（2SLS）]]中：
- **第一阶段：** 以Open RMOI前值预测当期Open RMOI，得到期望值
- **第二阶段：** 以Open RMOI期望值解释[[ri-ye-shou-yi-cha-xing-cheng-ji-zhi|日夜收益差]]

核心发现：Open RMOI期望值每增加1单位，期望日夜收益差增加1.18个单位。

## 与其他订单流指标的关系

- 与[[zhu-dong-mai-mai-yin-zi|主动买卖因子]]中的主动买入/卖出金额指标同属订单流分析范畴
- RMOI侧重于报价层面的缺口，主动买卖因子侧重于成交层面的方向性
- 两者在方法论上互补，可用于不同维度的市场微观结构分析