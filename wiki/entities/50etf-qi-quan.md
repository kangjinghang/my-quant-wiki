---
type: entity
title: 50ETF期权
created: 2020-02-28
updated: 2020-02-28
tags: [期权, 金融产品, 上证50ETF, 衍生品]
related: [bo-dong-lv-zi-chan, bo-dong-lv-jiao-yi-ce-lve, hu-shen-300-zhi-shu, delta-zhong-xing-dui-chong]
sources: ["[202002280907]微观资产配置系列波动率资产的三种设计思路及配置价值.md"]
---
# 50ETF期权

## 简介

上海证券交易所上市的以上证50ETF为标的的场内期权合约，2015年2月9日上市，是中国内地首只场内期权产品。本文所有波动率策略回测的基础标的。

## 关键特征

- **上市日期**：2015年2月9日
- **标的**：上证50ETF（510050）
- **合约类型**：认购期权与认沽期权
- **到期月份**：当月、下月及随后两个季月
- **行权方式**：欧式期权，到期日行权

## 在波动率策略中的应用

- **做空波动率**：基于Straddle、Strangle、Butterfly组合卖出期权，通过[[delta-zhong-xing-dui-chong|Delta中性对冲]]剥离方向性风险。
- **做多波动率**：买入Straddle组合，利用[[bo-dong-lv-zi-chan|波动率]]与标的的负相关性进行[[wei-bu-feng-xian-dui-chong|尾部风险对冲]]。
- **相对价值套利**：利用[[bo-dong-lv-qing-xie|波动率倾斜]]的均值回复特性进行Skew Trading。

## 数据特征

- 隐含波动率在71%的月份中高于已实现波动率，[[bo-dong-lv-feng-xian-yi-jia|波动率风险溢价]]均值1.45%、中位数2.12%。
- 周一收益率标准差2.15%，显著高于周二至周五的约1.6%。