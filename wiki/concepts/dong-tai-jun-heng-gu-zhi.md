---
type: concept
title: 动态均衡估值（BET_STD）
created: 2020-12-09
updated: 2020-12-09
tags: [选股因子, 估值因子, 标准化]
related: [jun-heng-gu-zhi-yin-zi-bet, garp-ce-lue]
sources: ["[202012091503]华安金工当价值遇见成长均衡估值因子量化基本面系列报告之三.md"]
---
# 动态均衡估值（BET_STD）

## 定义

动态均衡估值（BET_STD）是对[[jun-heng-gu-zhi-yin-zi-bet|均衡估值因子（BET）]]在时间序列上进行标准化处理后的衍生因子，用于反映BET在过去一年中的相对水平。

## 构建方法

$$BET\_STD = \frac{BET - MA(BET, 252)}{\sigma(BET, 252)}$$

即用过去252个交易日的均值和标准差对当前BET值进行Z-score标准化。

## 设计动机

1. **宏观环境影响**：静态均衡估值中枢会受宏观经济环境变化而上移或下移
2. **行业间不可比**：不同行业及行业内不同赛道的个股静态BET难以直接比较
3. **时间维度信息**：标准化后能捕捉个股BET相对于自身历史水平的偏离

## 回测表现

动态均衡估值因子在[[jun-heng-gu-zhi-yin-zi-bet|BET因子]]系列中表现最佳：
- BET_CAGR_STD在全市场Rank IC均值-4.75%，年化ICIR -3.52
- 优于静态BET_CAGR因子（Rank IC -4.05%，年化ICIR -3.15）

## 与静态因子的关系

静态BET与动态BET_STD之间的相关性处于较低水平，两者结合使用效果更佳。BET精选策略即同时利用保守法修正的静态因子与季度加权法修正的动态因子进行等权合成。
