---
type: entity
title: EasyBall策略
created: 2022-11-12
updated: 2022-11-12
tags: [可转债, 量化策略, 估值策略, 中金固收]
related: [zhuan-jin-gu-shou, shi-jian-qu-dong-zhuan-zhai-ce-lve, zhuan-zhai-gu-zhi-die-jia-zeng-qiang, cb-frame-strategy-2-0]
sources: ["[202211121445]中金转债事件驱动化学反应与Python实现转债年度展望系列2.md"]
---
# EasyBall策略

## 定义

EasyBall是[[zhong-jin-gu-shou|中金固收]]团队开发的转债估值选券策略，作为基础策略与各类事件信号叠加后可显著增强效果、降低回撤。该策略在《转债量化策略框架2.0》报告中有详细定义。

## 在事件驱动策略中的应用

EasyBall在本文中作为[[zhuan-zhai-gu-zhi-die-jia-zeng-qiang|转债估值叠加增强]]的核心工具，贯穿四类事件策略：

- **减持计划 + EasyBall**：在年化25.8%的基础上进一步提升至更令人满意的水平
- **股权质押 + EasyBall**：最大回撤不足14%，达到很多基础偏债策略也无法达到的水平
- **定增过会 + EasyBall**：对事件驱动效果亦有帮助

## 核心特征

EasyBall本质上是一个转债估值维度的筛选策略，通过控制转债估值水平来增强各类事件信号的效果。其与事件信号的叠加体现了"估值+事件"双重过滤的量化思路。

## 局限

EasyBall的具体定义和参数在本文中未详细说明，需追溯引用的报告《转债量化策略框架2.0》。
