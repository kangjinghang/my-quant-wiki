---
type: concept
title: 隐含波动率法
created: 2021-04-18
updated: 2021-04-18
tags: [可转债, 低估策略, 隐含波动率, 中金固收]
related: [shuang-pai-ming-fa, shuang-fen-wei-shu-fa, knn-jin-lin-fen-zu-ding-jia-fa, ke-zhuan-zhai]
sources: ["[202104181424]中金固收可转债至少有错位低估策略优化与Python实现.md"]
---
# 隐含波动率法

## 定义

隐含波动率法是可转债简易低估策略中最简单的一种，直接选择隐含波动率较低的一部分转债即可。

## 操作方法

计算全市场转债的隐含波动率，选择隐含波动率排名最低的若干只转债。

## 特点

- 操作最为简单
- 单一指标筛选，逻辑直接
- 作为基准比较方法之一

## 与其他方法的比较

在[[zhong-jin-gu-shou|中金固收]]的比较中，隐含波动率法的综合表现不如[[shuang-pai-ming-fa|双排名法]]稳健。