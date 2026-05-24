---
type: entity
title: 国债期货
created: 2022-12-08
updated: 2022-12-08
tags: [金融产品, 期货, 固定收益, 利率衍生品]
related: [zhong-guo-jin-rong-qi-huo-jiao-yi-suo, guo-zhai-qi-huo-ding-dan-liu-jiao-yi-ce-lue, ding-dan-liu-jiao-yi]
sources: ["[202212082202]中金固收量化国债期货订单流交易策略初探固收量化探索系列.md"]
---
# 国债期货

国债期货是以国债为标的资产的标准化期货合约，在中国由[[zhong-guo-jin-rong-qi-huo-jiao-yi-suo|中国金融期货交易所]]（中金所）上市交易，是流动性相对较好的利率衍生品品种。

## 交易特征

- **主力合约**：十年期国债期货（T合约）为本维基所收录订单流策略的核心交易标的
- **数据频率**：每0.5秒更新一次五档[[level-2-shu-ju|行情数据]]
- **价格变动特征**：大多数时间内每tick变动不超过一跳价，使得买一卖一订单流估算具有参考性
- **日内交易**：适合日内趋势跟踪策略，交易日结束时强制平仓

## 在维基中的应用

[[zhong-jin-gu-shou|中金固收]]团队基于国债期货的盘口数据，构建了[[guo-zhai-qi-huo-ding-dan-liu-jiao-yi-ce-lue|订单失衡堆积趋势跟踪策略]]，通过[[zhu-dong-mai-mai-dan-gu-suan|主动买卖单估算]]和[[ding-dan-shi-heng|订单失衡]]信号捕捉日内短期供需失衡。