---
type: concept
title: KyFactor特色因子体系
created: 2024-01-05
updated: 2024-01-05
tags: [因子体系, 因子投资, 开源金工, KyFactor]
related: [kyfactor, yin-zi-he-cheng, yin-zi-ze-shi, yin-zi-jia-quan-fang-shi-dui-bi, cong-ming-qian-yin-zi, ceng-ci-ju-lei]
sources: ["[202401051800]KyFactor特色因子体系与应用开源金工.md"]
---
# KyFactor特色因子体系

## 定义

KyFactor特色因子体系是[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源证券金融工程团队]]在其四年因子研究成果基础上，系统整合构建的多维度因子库。体系涵盖**交易行为、资金流、基本面、关联网络**四大维度共18个精选因子，每个因子均有深度报告支撑。

## 四大维度

### 交易行为（6个因子）
挖掘市场参与者行为特征中的alpha，追踪"聪明钱"动向，精细化表达A股反转效应。代表因子包括[[cong-ming-qian-yin-zi|smart_money]]、[[li-xiang-fan-zhuan-yin-zi|ideal_reverse]]、active_trading、ideal_vol等。此类因子换手率极高，年度单边换手率最高可达10倍以上。

### 资金流（5个因子）
监测市场投资者买卖行为，跟踪北向资金调仓动作。在个人投资者占据A股主要生态位的背景下，大小单刻画的"羊群效应"是显著的alpha来源。代表因子包括[[da-dan-xiao-dan-can-cha-yin-zi|large/small_trader_ret_error]]。

### 基本面（4个因子）
以具有领先性的分析师预期数据为核心，涵盖业绩超预期和盈利调整两个维度，同时囊括传统基本面财务指标的升级改进。代表因子包括merge_sue、consensus_adjustment。

### 关联网络（3个因子）
开源金工研究方向的拓展，重点捕获局域网内相似个股间的关联效应。在机构持仓和大小单行为相似性上均有不错表现。代表因子包括offense_defense、traction_ns。

## 因子相关性

不同大类因子之间整体相关性较弱，但部分因子间关联度较高：
- large_trader_ret_error与small_trader_ret_error相关系数-0.82（刻画机构vs个人投资者的对立行为）
- offense_defense与long_momentum2相关系数0.65（两者均侧重长期趋势）

通过[[ceng-ci-ju-lei|层次聚类]]方法可定量分组，揭示因子间同质性。

## 因子近期表现分化

2022年以来的市场风格切换（核心资产→小市值/微盘股）导致因子表现分化：
- **保持竞争力**：捕捉反转效应的因子（smart_money、ideal_reverse、ideal_vol、active_trading等）
- **失效风险**：分析师一致预期维度（merge_sue、consensus_adjustment）和部分关联网络因子（traction_ns）

## 与现有研究框架的关联

KyFactor体系与开源金工此前提出的[[yin-zi-qie-ge-lun|因子切割论]]一脉相承——[[yin-zi-ze-shi|因子择时]]中滚动RankIC筛选的思路，本质上是因子切割论在时间维度上的应用。