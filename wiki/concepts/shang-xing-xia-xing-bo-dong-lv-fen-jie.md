---
type: concept
title: 上行/下行波动率分解
created: 2022-09-20
updated: 2022-09-20
tags: [波动率, 方向分解, 高频数据]
related: [yi-shi-xian-bo-dong-lv, yi-shi-xian-tiao-yue-bo-dong-yin-zi-zu, da-cheng-xiao-cheng-tiao-yue-fen-jie]
sources: ["[202209201106]广发金融工程基于股价跳跃模型的因子研究高频数据因子研究系列九.md"]
---
# 上行/下行波动率分解

将[[yi-shi-xian-bo-dong-lv|已实现波动率（RV）]]按正/负收益率拆分为上行分量与下行分量的方法，由Barndorff等（2010）在《Measuring Downside Risk-Realised Semivariance》中首次提出。

## 定义

- **上行波动率（RV⁺）：** 仅对正收益率求平方和，依概率收敛于上行跳跃波动加积分波动率的一半
- **下行波动率（RV⁻）：** 仅对负收益率求平方和，依概率收敛于下行跳跃波动加积分波动率的一半

## 理论意义

上行波动率和下行波动率分别捕获了股价正向与负向跳跃的信息。Bollerslev等（2020）在此基础上构建了上行减下行的波动不对称因子（RJVP），反映跳跃波动的不对称性（即正向跳跃减负向跳跃），并将其归一化后实证证实对收益率预测作用更显著。

## 在因子构建中的应用

方向分解是[[yi-shi-xian-tiao-yue-bo-dong-yin-zi-zu|已实现跳跃波动因子族]]构建的两大维度之一（另一维度为[[da-cheng-xiao-cheng-tiao-yue-fen-jie|大程/小程跳跃分解]]），两者交叉产生9种方向×大小因子组合。