---
type: entity
title: 中国金融期货交易所（CFFEX）
created: 2022-12-08
updated: 2022-12-08
tags: [组织, 交易所, 期货, 数据源]
related: [guo-zhai-qi-huo, zhu-dong-mai-mai-dan-gu-suan, level-2-shu-ju]
sources: ["[202212082202]中金固收量化国债期货订单流交易策略初探固收量化探索系列.md"]
---
# 中国金融期货交易所（CFFEX）

中国金融期货交易所（China Financial Futures Exchange，简称中金所）是经国务院同意、中国证监会批准设立的专门从事金融期货、期权等金融衍生品交易与结算的公司制交易所。

## 在维基中的角色

中金所是[[guo-zhai-qi-huo|国债期货]]数据的提供方。在本维基所收录的订单流策略研究中，中金所提供的每0.5秒五档挂单[[level-2-shu-ju|切片数据]]是[[zhu-dong-mai-mai-dan-gu-suan|主动买卖单估算]]的基础数据源。值得注意的是，中金所的tick数据不包含逐笔成交数据和逐笔挂单撤单数据，这构成了订单流估算方法的核心约束条件。