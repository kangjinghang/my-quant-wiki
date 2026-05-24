---
type: concept
title: 股权质押因子
created: 2022-11-12
updated: 2022-11-12
tags: [可转债, 事件驱动, 股权质押, 量化因子]
related: [shi-jian-qu-dong-zhuan-zhai-ce-lve, jian-chi-ji-hua-yin-zi, gu-fen-hui-gou-yin-zi, ding-zeng-guo-hui-yin-zi, easy-ball]
sources: ["[202211121445]中金转债事件驱动化学反应与Python实现转债年度展望系列2.md"]
---
# 股权质押因子

## 定义

股权质押比例提升的转债作为选券信号。属于[[shi-jian-qu-dong-zhuan-zhai-ce-lve|事件驱动转债策略]]中的正面因子，与直观印象中"高质押=高风险"的认知相反。

## 筛选条件

- 过去100天内（自然日，含非交易日）股权质押比例超过总股本的3%

## 回测表现

- **效果**：长期有超额回报
- **最大回撤**：小于等权指数
- **叠加EasyBall**：最大回撤不足14%（很多基础偏债策略也无法达到的水平）

## 反直觉逻辑

提高股权质押对转债偏正面的原因：
1. 还能提高质押率的公司，原本就不处在质押很满的阶段——因此策略最大回撤也小于等权指数
2. 股东在资金上有适度的紧迫性，对于转债而言并非坏事
