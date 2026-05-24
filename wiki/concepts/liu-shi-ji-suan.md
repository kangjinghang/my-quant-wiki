---
type: concept
title: 流式计算
created: 2024-08-09
updated: 2024-08-09
tags: [计算优化, 滚动算子, 流式算法, 量化开发]
related: [cython, ji-ben-mian-yin-zi-wa-jue-tong-yi-kuang-jia]
sources: ["[202408090831]逐鹿Alpha专题报告二十二FactorZooII基本面因子挖掘统一框架.md"]
---
# 流式计算

## 定义

一种针对滚动算子（如slope、resi、rsquare等）的底层优化算法，通过增量式更新替代全量重算，将计算复杂度从O(M×T×N)降至O(B×T)，其中M为股票数量、T为时间长度、N正比于Rolling窗口长度、B为常数。

## 在因子挖掘中的应用

在[[ji-ben-mian-yin-zi-wa-jue-tong-yi-kuang-jia|基本面因子挖掘统一框架]]中，流式计算与[[cython|Cython]]结合用于底层复杂算子优化。

### 性能数据

以`ts_regression_slope`算子为例（单只股票、两个因子、1000次T=12的滚动回归）：

| 方法 | 耗时 | 加速倍数 |
|------|------|----------|
| scipy.stats.linregress（基准） | 8.15秒 | 1× |
| Cython优化 | ~0.85秒 | ~9.6× |
| Cython + 流式计算 | ~0.07秒 | ~116× |

其中Cython贡献约9.6倍加速，流式计算额外贡献约12倍加速。

## 核心思想

传统滚动回归每次窗口移动都需重新计算完整回归；流式计算通过维护增量统计量（如滚动均值、滚动协方差），窗口滑动时仅做增量更新，避免重复计算。

## 与传统方法的对比

传统`groupby + rolling apply`的计算复杂度为O(M×T×N)，在大规模因子计算中效率极低。流式计算将内层滚动计算从O(N)降为O(1)，实现了数量级的性能提升。
