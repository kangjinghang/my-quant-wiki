---
type: entity
title: ETF（交易所交易基金）
created: 2024-06-07
updated: 2026-05-23
tags: ["金融产品", "ETF", "指数投资", "被动投资"]
related: ["etf-zong-he-ping-jia-fang-fa", "gen-zong-pian-li-du", "zhe-yi-jia-shui-ping", "iopv", "etf-zi-jin-liu", "fei-kuan-ji-etf", "chi-cang-zhan-bi-bian-dong", "kai-yuan-zheng-quan-jin-gong-tuan-dui"]
sources: ["[202406071642", "[202409240755"]基于跟踪偏离度折溢价和流动性的ETF综合评价方法.md", "[202409240755]如何使用ETF资金流指导投资开源金工.md"]
---
# ETF（交易所交易基金）

## 概述

交易所交易基金（Exchange Traded Fund，简称ETF）是一种跟踪"标的指数"变化、在证券交易所上市交易的开放式基金，兼具股票和基金的特性。投资者可以通过投资ETF来获得与该指数基本相同的收益率。

截至2024年7月末，A股股票ETF合计规模超过2万亿元，占A股流通市值的3%，成交额与A股成交额之比一度超过10%。

## 分类体系

ETF可按多个维度进行分类：

- **按标的指数类型**：[[fei-kuan-ji-etf|宽基ETF与非宽基ETF]]。非宽基ETF可进一步细分为主题指数、行业指数、风格指数、策略指数等。
- **按管理方式**：被动型ETF与增强型ETF。
- **按持仓集中度**：高集中度ETF与低集中度ETF。
- **按交易活跃度**：高换手ETF与低换手ETF。

## 获得份额方式

1. **向基金公司申购：** 以一篮子股票换取ETF份额（一级市场）
2. **二级市场买入：** 在交易所像股票一样买卖ETF份额（二级市场）

## 市场发展与现状

2018年以前，宽基ETF占比可达80%以上。2018年后随主题投资兴起，宽基ETF占比下降。2024年以[[yang-xing-hui-jin|中央汇金]]为代表的"国家队"大幅增持宽基ETF，宽基ETF规模占比回升至70%以上。

随着各家基金公司对ETF产品的布局，目前市场中跟踪同一个指数尤其是常见指数的ETF往往有多只。这些ETF在基金规模、流动性、跟踪指数的偏差等方面各不相同，投资者需要选择其中一只进行配置。国内主要指数均有对应的ETF产品，覆盖沪深300、中证500、中证1000、创业板指、科创50、上证50等，各指数的ETF产品数量和规模差异显著。

## 评价维度

根据[[wang-qi|王琦]]和[[tian-jing-hang|田靖航]]提出的[[etf-zong-he-ping-jia-fang-fa|ETF综合评价方法]]，评价ETF需从三个维度综合考量：

1. **[[gen-zong-pian-li-du|跟踪偏离度]]：** 衡量基金管理质量
2. **[[zhe-yi-jia-shui-ping|折溢价水平]]：** 衡量二级市场交易成本
3. **[[dan-wei-bian-dong-cheng-jiao-e|流动性（单位变动成交额）]]：** 衡量交易冲击成本

## 在量化研究中的角色

ETF每天披露申购赎回清单，据此可计算ETF对各成分股的持仓金额及资金流向，这为构建[[etf-zi-jin-liu|ETF资金流]]因子提供了数据基础。[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]的研究发现，ETF资金流对未来收益具有显著的负向预测能力。