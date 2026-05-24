---
type: entity
title: EasyBall策略
created: 2023-06-03
updated: 2023-06-03
tags: [可转债, 策略, 基准]
related: [ke-zhuan-zhai, zhong-jin-gu-shou, ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia]
sources: ["[202306031420]中金可转债弹性余波和代偿转债下半年展望及6月十大转债.md"]
---
# EasyBall策略

EasyBall是[[zhong-jin-gu-shou|中金固收]]团队构建的可转债基准策略，用于衡量转债市场基础收益水平以及评估主动择券策略的超额收益能力。

## 策略定位

EasyBall作为转债市场的被动基准，其核心作用在于提供一个不依赖主动选券能力的参照系。当转债基金、转债指数的回报与EasyBall差距极小时，说明主动择券难以获得超额收益。

## 2023年表现

2023年前五个月，EasyBall年内回报为2.71%，与转债指数（2.48%）和转债基金（2.14%）差距极小。这一"无差别"现象正是报告分析[[di-bo-dong-lv-huan-jing|低波动率环境]]对择券效果影响的起点。

## 与其他策略的关系

在[[ji-qi-xue-xi-yu-ce-bo-dong-lv|机器学习预测波动率]]策略中，EasyBall被用作前置筛选工具——先通过EasyBall筛选基础券池，再利用XGBoost预测的波动率进行排序，构建高弹性进攻性策略。