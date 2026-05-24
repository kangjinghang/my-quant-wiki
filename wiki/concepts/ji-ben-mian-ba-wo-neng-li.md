---
type: concept
title: 基本面把握能力（AFP）
created: 2022-05-30
updated: 2022-05-30
tags: [基金评价, 基本面, Alpha]
related: [ji-jin-shuang-chong-tiao-zheng-alpha, wen-jian-xing-fof-zu-he, jiao-yi-neng-li-ping-jia]
sources: ["[202205301456]华安金工FOF赋能绝对收益基金组合构建实战上量化绝对收益之路系列之二.md"]
---
# 基本面把握能力（AFP）

## 定义

基于Jiang & Zheng（2018）论文《Active Fundamental Performance》提出的基金评价指标。衡量基金经理对基本面的判断力，定义为基金个股投资权重与基准偏离度，与股票后续盈利公告期间累计异常收益（CAR）的协方差。

## 计算方法

$$AFP_{j,t} = \frac{1}{N} \sum_i (w_{i,j,t} - w_{i,b,t}) \times CAR_{i,t}$$

- $w_{i,j,t}$：基金j在t期持有股票i的权重
- $w_{i,b,t}$：基准组合中股票i的权重（国内统一设为0）
- $CAR_{i,t}$：股票i在季度盈利公告窗口【-5, +5】天的累计异常收益

## 直觉解释

盈利公告是股价收敛至基本价值的关键时期。如果基金经理超配的股票在盈利公告后表现优异，说明基金经理对基本面有较好的判断力。

## 数据更新周期

回溯半年计算AFP指标。例如4月底的AFP指标采用：去年年报和今年一季报的投资组合数据，以及个股年报和一季报公布日期附近的CAR。

## 在FOF组合中的应用

作为权益基金评价指标之一，权重占10%。在[[wen-jian-xing-fof-zu-he|稳健型FOF组合]]选基因子中与[[ji-jin-shuang-chong-tiao-zheng-alpha|双重调整Alpha]]、[[calmar-bi-lu|Calmar比率]]等搭配使用。