---
type: concept
title: EasyBall策略
created: 2023-08-13
updated: 2023-08-13
tags: [可转债, 量化策略, 低估值筛选, 中金固收]
related: [easyball-plus-ce-lue, xi-la-zi-mu-ce-lue, ke-zhuan-zhai, zhong-jin-gu-shou, yang-bing]
sources: ["[202308131428]中金固收可转债详解进阶策略希腊字母与EasyBallPlus.md"]
---
# EasyBall策略

## 定义

EasyBall是[[zhong-jin-gu-shou|中金固收]]提出的可转债基础粗筛策略，通过转债价格与溢价率的双排名法剔除高估值品种。其核心公式为：

> 对于转债i：TR(i) = 价格排名（从小到大）+ 溢价率排名（从小到大），取TR排名在前50%的转债

## 策略定位

作者明确指出EasyBall"已不是最精准的策略"，甚至在其最初构思时也未被定位为精准择券工具，而是一个"此条件下更容易赚钱"的**粗选标准**。EasyBall的本质是将全市场转债一分为二，快速剔除高估值品种。

## Python实现

```python
def easyball(obj, codes, date, tempCodes, dfAssetBook):
    srs = obj.Close.loc[date, tempCodes].rank(ascending=True)
    srs += obj.ConvPrem.loc[date, tempCodes].rank(ascending=True)
    return srs[srs < srs.median()].index.to_list()
```

该实现基于[[ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia|可转债策略回测框架]]的[[han-shu-shi-bian-cheng-jie-kou|函数式编程接口]]，仅用三行代码完成筛选。

## 策略演进

EasyBall作为基础筛选层，后续衍生出两个进阶变种：

1. **[[easyball-plus-ce-lue|EasyBall Plus]]**：在EasyBall基础上叠加正股动量因子和预剔除步骤，年化回报约28%
2. **[[xi-la-zi-mu-ce-lue|希腊字母策略]]**：摒弃EasyBall的简单排名法，转而基于BS模型希腊字母进行精细择券

## 历史地位

EasyBall是中金固收转债量化策略体系的起点和基石。尽管精度有限，但其简洁性和直观性使其成为转债投资者广泛使用的入门级筛选工具。在[[easyball-plus-ce-lue|EasyBall Plus]]策略中，EasyBall仍保留为构建流程的第一步。