---
type: entity
title: AShareMoneyFlow表
created: 2022-09-04
updated: 2022-09-04
tags: [数据表, 万得, 资金流]
related: [wan-de, da-xiao-dan-zhong-ding-biao, cnir-yin-zi]
sources: ["[202209042126]大小单重定标与资金流因子改进开源金工.md"]
---
# AShareMoneyFlow表

AShareMoneyFlow是[[wan-de|万得（Wind）]]数据终端提供的Level-2资金流向数据表，包含个股每日按大单/小单分类的买入金额、卖出金额等字段。该数据表是[[cnir-yin-zi|CNIR因子]]及传统资金流因子（NI、NIR、NIPCT）的核心数据来源。

## 数据字段

该表按传统四级标准（超大单>100万、大单20-100万、中单4-20万、小单<4万）分类提供以下字段：

- 买入金额（B）与卖出金额（S）
- 主动买入金额与主动卖出金额
- 净流入（NI = B - S）
- 净流入率（NIR = (B-S)/(B+S)）
- 净流入占比（NIPCT = (B-S)/总成交金额）

## 与逐笔数据的关系

本报告中，AShareMoneyFlow表用于CNIR因子的全市场测试，而深市逐笔数据用于[[da-xiao-dan-zhong-ding-biao|大小单重定标]]的参数敏感性分析。CNIR因子的创新之处在于将传统分类中的超大单、大单和中单合并为[[guang-yi-zhu-li-zi-jin|广义主力资金]]，从而在无需逐笔数据的情况下近似实现低阈值重定标的效果。