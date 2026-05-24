---
type: concept
title: 大单/小单残差因子（large/small_trader_ret_error）
created: 2024-01-05
updated: 2024-01-05
tags: [资金流因子, 市场微观结构, KyFactor]
related: [kyfactor-te-se-yin-zi-ti-xi, fan-zhuan-yin-zi-de-wei-guan-jie-gou, zhu-dong-mai-mai-yin-zi]
sources: ["[202401051800]KyFactor特色因子体系与应用开源金工.md"]
---
# 大单/小单残差因子（large/small_trader_ret_error）

## 定义

大单残差因子（large_trader_ret_error）和小单残差因子（small_trader_ret_error）是[[kyfactor-te-se-yin-zi-ti-xi|KyFactor特色因子体系]]中资金流维度的核心因子对，分别刻画市场中偏机构类型投资者和偏个人类型投资者的买卖行为差异。

## 核心发现

### 高度负相关
两因子的时序RankIC相关系数为**-0.82**，呈现极强的负相关性。底层原因在于：
- 大单残差因子刻画机构投资者的交易行为
- 小单残差因子刻画个人投资者的交易行为
- 两类投资者的操作行为通常是反向的

### 市场微观结构含义
这一负相关性深刻揭示了A股市场微观结构的对立性，与开源金工此前在[[fan-zhuan-yin-zi-de-wei-guan-jie-gou|反转因子微观结构]]研究中的发现一脉相承——大单成交是反转之力的微观来源，而大单与小单行为的对立正是这一效应的载体。

## 在KyFactor体系中的定位

两个因子属于资金流维度，通过[[ceng-ci-ju-lei|层次聚类]]分析被定量归为同一组。在因子合成中，由于高度负相关，两者可能携带冗余信息，需要关注合成时的信息重叠问题。

## 与其他资金流因子的关联

这一因子对与[[zhu-dong-mai-mai-yin-zi|主动买卖因子]]的研究逻辑相通，均从订单流的角度刻画市场参与者的行为差异，但侧重点不同——主动买卖因子关注主动买卖金额比例，而大单/小单残差因子关注残差收益。