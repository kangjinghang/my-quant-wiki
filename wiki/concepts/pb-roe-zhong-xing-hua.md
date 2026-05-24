---
type: concept
title: PB-ROE中性化
created: 2022-08-17
updated: 2022-08-17
tags: [因子中性化, PB-ROE, 盈利因子, 估值控制]
related: [cai-bao-yin-zi-gou-jian-kuang-jia, gu-zhi-yin-zi-ep-bp, zhong-yin-liang-hua-tuan-dui]
sources: ["[202208172102]财报因子构建框架初探中银量化多因子选股系列一.md"]
---
# PB-ROE中性化

在传统"市值+行业"中性化基础上引入B/P（账面市值比）作为控制变量的因子处理方法，由[[zhong-yin-liang-hua-tuan-dui|中银量化团队]]在[[cai-bao-yin-zi-gou-jian-kuang-jia|财报因子构建框架]]中提出。

## 核心逻辑

同一行业、市值相近但估值不同的两个公司（如ROE均为20%，但PB分别为3和2），其ROE因子信号背后的Alpha强度存在差异——低估值公司（PB=2）的ROE更有可能蕴含更强的超额收益。传统中性化无法捕捉这种差异。

## 中性化公式

在原有的"行业+市值（自由流通市值取对数）"中性化基础上，加入B/P因子：

> 因子_中性化 = 因子_原始 ~ 行业 + ln(自由流通市值) + B/P

## 实证效果

引入B/P中性化后，大部分盈利和成长相关因子的表现显著提升：

- **RankIC**：普遍提升
- **多头超额收益**：显著增强
- **多空超额收益**：显著增强

## 与估值因子的关系

本方法揭示了[[gu-zhi-yin-zi-ep-bp|估值因子（EP/BP）]]的另一种使用方式——B/P不仅可作为独立的选股因子（价值投资），还可以作为盈利因子的中性化工具，剔除估值差异对盈利因子信号的干扰。这与[[gu-zhi-bian-dong-yin-zi-dep|估值变动因子（dEP）]]中"关注估值变化"的思路形成互补。