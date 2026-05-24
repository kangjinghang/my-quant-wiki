---
type: concept
title: PPI（生产者价格指数）
created: 2023-07-17
updated: 2023-07-17
tags: [宏观经济, 价格指数, 经济周期]
related: [zi-dong-hua-jin-rong-shu-ju-fen-xi, hua-tai-jin-gong]
sources: ["[202307170744]华泰金工基于GPT的自动化金融数据分析.md"]
---
# PPI（生产者价格指数）

## 定义

PPI（Producer Price Index）是衡量工业企业产品出厂价格变动趋势和程度的宏观经济指标，反映生产环节的价格变动情况。PPI是判断通货膨胀和经济周期位置的重要参考。

## 在本文中的角色

PPI数据作为[[zi-dong-hua-jin-rong-shu-ju-fen-xi|GPT自动化金融数据分析]]的演示案例。[[hua-tai-jin-gong|华泰金工]]上传了1993年1月至2023年5月的中国PPI月度数据，要求GPT完成两项任务：

1. 绘制PPI走势图并标注每轮经济周期（约4年）的最高点和最低点
2. 用ARIMA法预测PPI未来48个月趋势，判断触底回升时点

## GPT分析结论

GPT通过ARIMA(2,0,0)模型预测PPI将于2023年7月触底回升。GPT同时提示"这只是一种预测，实际结果可能会受到许多不可预测因素的影响"。

## 关键分析步骤

- 使用48个月滑动窗口识别约4年经济周期
- ADF检验判断序列平稳（p值<0.05，差分阶数d=0）
- ACF/PACF图初步判断AR和MA阶数
- AIC比较确定最优参数组合ARIMA(2,0,0)