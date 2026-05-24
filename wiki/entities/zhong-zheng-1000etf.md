---
type: entity
title: 中证1000ETF
created: 2023-09-08
updated: 2023-09-08
tags: [ETF, 指数基金, 中证1000]
related: [hu-shen-300-zhi-shu, zhong-zheng-500-zhi-shu, zi-dong-shu-hui-xing-qi-quan-chan-pin, delta-dui-chong-shou-yi-fu-zhi-ce-lue]
sources: ["[202309080841]广发金融工程基于ETF的自动赎回型期权产品收益复制策略.md"]
---
# 中证1000ETF

跟踪中证1000指数的交易所交易基金（ETF），代表A股小市值公司的整体表现。中证1000指数由全部A股中剔除中证800指数成份股后，规模偏小且流动性较好的1000只股票组成。

## 在本研究中的应用

在[[guang-fa-jin-rong-gong-cheng|广发金融工程]]的收益复制策略研究中，以某上市中证1000ETF产品为例，以其单位复权净值作为标的价格数据，进行[[zi-dong-shu-hui-xing-qi-quan-chan-pin|自动赎回型期权产品]]的[[delta-dui-chong-shou-yi-fu-zhi-ce-lue|Delta对冲收益复制策略]]回测。

## 回测特征

- 回测区间：2018年10月29日至2023年7月21日
- 作为中小市值代表指数，波动率相对较高，适合雪球产品的票息定价场景