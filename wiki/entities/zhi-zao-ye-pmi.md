---
type: entity
title: 制造业PMI
created: 2023-12-07
updated: 2023-12-07
tags: [经济指标, 领先指标, 制造业]
related: [oecd-zhong-guo-ling-xian-zhi-shu, shui-ping-yin-zi-fu-xie-lv-yin-zi-qu-lv-yin-zi, gun-dong-lars-bian-liang-xuan-ze]
sources: ["[202312071646]债券预期收益框架与久期择时策略开源金工.md"]
---
# 制造业PMI

## 基本信息

制造业采购经理指数（Purchasing Managers' Index, PMI）是国家统计局每月公布的制造业景气度指标，是经济领先指标的重要组成部分。其优势在于公布及时（次月初），在宏观变量中时效性较高。

## 在久期择时中的应用

在[[zhai-quan-yu-qi-shou-yi-kuang-jia|债券预期收益框架]]的预判视角中，制造业PMI通过[[gun-dong-lars-bian-liang-xuan-ze|滚动LARS变量选择]]被选入水平因子预测的最优5变量组合。

宏观变量预处理中，对制造业PMI进行了[[gun-dong-ji-tiao-yu-hp-lv-bo|滚动季调与HP滤波]]处理，过滤了季节性和异常值噪声，保留了主要趋势。对[[shui-ping-yin-zi-fu-xie-lv-yin-zi-qu-lv-yin-zi|水平因子]]具有正向预测效应。