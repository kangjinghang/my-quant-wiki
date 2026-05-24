---
type: entity
title: KyFactor
created: 2024-01-05
updated: 2024-01-05
tags: [因子库, 数据库, 开源金工, 因子投资]
related: [kyfactor-te-se-yin-zi-ti-xi, kai-yuan-zheng-quan-jin-gong-tuan-dui, yin-zi-he-cheng]
sources: ["[202401051800]KyFactor特色因子体系与应用开源金工.md"]
---
# KyFactor

## 概述

KyFactor是[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源证券金融工程团队]]自主构建的特色因子数据库，是团队四年因子研究成果的体系化整合产品。与追求因子覆盖广度的做法不同，KyFactor更注重在因子深度上发力，每个因子均有对应的深度报告阐述构造逻辑与历史表现。

## 因子体系架构

KyFactor涵盖四大维度共18个精选因子：

| 维度 | 因子数量 | 代表因子 | 核心逻辑 |
|------|---------|---------|---------|
| 交易行为 | 6 | [[cong-ming-qian-yin-zi\|smart_money]]、[[li-xiang-fan-zhuan-yin-zi\|ideal_reverse]]、active_trading、ideal_vol | 挖掘市场参与者行为特征中的alpha，追踪聪明钱动向，精细化表达A股反转效应 |
| 资金流 | 5 | [[da-dan-xiao-dan-can-cha-yin-zi\|large/small_trader_ret_error]] | 监测投资者买卖行为，跟踪北向资金调仓，捕捉大小单的"羊群效应" |
| 基本面 | 4 | merge_sue、consensus_adjustment | 以分析师预期数据为核心，涵盖业绩超预期和盈利调整两个维度 |
| 关联网络 | 3 | offense_defense、traction_ns | 捕获局域网内相似个股间的关联效应，基于机构持仓和大小单行为相似性 |

## 因子表现特征

- **有效性**：大部分因子在2013-2023年全区间内表现出显著选股能力
- **换手率差异**：偏量价因子换手率极高（年化超10倍），偏基本面和低频因子换手率较低
- **近期失效风险**：分析师一致预期维度因子（merge_sue、consensus_adjustment）和部分关联网络因子（traction_ns）自2022年以来走平或回撤
- **反转类因子稳健**：smart_money、ideal_reverse等捕捉反转效应的因子在当前市场环境保持竞争力

## 合成因子表现

18个因子经[[yin-zi-he-cheng|等权合成]]后：
- RankIC均值11.28%，年化ICIR 5.36
- 正IC频率超95%
- 多空年化收益42%

## 关键定位

KyFactor代表了开源金工从单因子研究向体系化因子投资的升级，是团队在实证行为金融学和市场微观结构领域多年原创性成果的集中体现。