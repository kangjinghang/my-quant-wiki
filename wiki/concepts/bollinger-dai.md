---
type: concept
title: Bollinger带（布林带）
created: 2022-10-28
updated: 2022-10-28
tags: [通道技术, 技术分析, 间接法]
related: [tong-dao-ji-shu, zhi-jie-fa-yu-jian-jie-fa, donchian-tong-dao]
sources: ["[202210281436]国君配置通道技术之历史沿革直接法vs间接法通道技术面面观系列之01.md"]
---
# Bollinger带（布林带）

Bollinger带是20世纪80年代由John Bollinger受期权交易影响引入的一种技术分析工具，是[[tong-dao-ji-shu|通道技术]]中应用最广泛的[[zhi-jie-fa-yu-jian-jie-fa|间接法]]模型。

## 历史背景

Bollinger带的思想渊源可追溯至1970年代末Jim Yates提出的期权策略频谱（Option Strategy Spectrum），即利用风险指标对底层资产超涨超跌状态进行分析。Bollinger将这一思想抽象化，使得无论任意投资标的（股票、外汇、商品或期货），还是任意时间框架（每日、每周、每月或每年），Bollinger带均可良好适应。

## 标准公式

```
中带（MB）= SMA(Close, N)
上带（UB）= MB + k × Std(Close, N)
下带（LB）= MB - k × Std(Close, N)
```

其中SMA为简单移动平均，Std为滚动N周期标准差，k通常取2。

**变形版本：** 指数型Bollinger带使用指数加权计算中枢和标准差。

## 正规化指标

由于中枢（均线）与绝对价格高度相关，实际使用时需借助"进阶信息"消除量纲：

### %b指标
正规化百分比指标，衡量价格相对于带宽的位置：
```
%b = (Price - LB) / (UB - LB)
```

### BandWidth指标
表征通道相对宽度：
```
BandWidth = (UB - LB) / MB
```

两者均已消除Bollinger带本身的量纲信息。

## 22条使用规则

在2001年出版的《Bollinger on Bollinger Bands》中，Bollinger本人提出了15条使用规则，后扩展至22条。由于通道技术存在共性，这些规则对一般通道技术也具参考意义。