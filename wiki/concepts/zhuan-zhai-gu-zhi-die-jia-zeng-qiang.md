---
type: concept
title: 转债估值叠加增强
created: 2022-11-12
updated: 2022-11-12
tags: [可转债, 估值策略, 叠加增强, 量化策略]
related: [shi-jian-qu-dong-zhuan-zhai-ce-lve, easy-ball, cb-frame-strategy-2-0]
sources: ["[202211121445]中金转债事件驱动化学反应与Python实现转债年度展望系列2.md"]
---
# 转债估值叠加增强

## 定义

将事件信号与[[easy-ball|EasyBall]]估值策略叠加，通过控制转债估值水平来显著提升各事件策略效果并降低回撤的通用增强手段。

## 应用效果

在[[shi-jian-qu-dong-zhuan-zhai-ce-lve|事件驱动转债策略]]的四类事件中均有验证：

- **减持计划 + EasyBall**：在年化25.8%的基础上进一步提升
- **股份回购 + EasyBall**：虽叠加但起手即为负Alpha，无法挽回
- **股权质押 + EasyBall**：最大回撤不足14%，很多基础偏债策略也无法达到的水平
- **定增过会 + EasyBall**：对事件驱动效果有增强帮助

## 方法论意义

体现了"估值+事件"双重过滤的量化思路：事件信号提供方向性判断，估值控制提供安全边际。两者叠加产生1+1>2的效果，是[[cb-frame-strategy-2-0|cb.frameStrategy 2.0]]框架下策略组合的标准范式。
