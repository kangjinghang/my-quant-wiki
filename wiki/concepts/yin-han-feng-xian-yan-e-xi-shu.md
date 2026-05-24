---
type: concept
title: 隐含风险厌恶系数（Lambda）
created: 2025-04-13
updated: 2025-04-13
tags: [风险偏好, CAPM, BL模型]
related: [black-litterman-mo-xing, gu-shou-jia-zhi-neng-ti]
sources: ["[202504131421]中金固收智能体1BL模型小模型实践.md"]
---
# 隐含风险厌恶系数（Lambda）

## 定义

隐含风险厌恶系数（Lambda）衡量市场组合单位方差所要求的超额收益补偿，是[[black-litterman-mo-xing|BL模型]]中计算先验收益率的关键参数。

## 计算方法

$$\lambda = \frac{E[R_{mkt}] - r_f}{\sigma_{mkt}^2}$$

以750日日度数据计算市场组合收益，Lambda为年化超额收益除以年化方差的比值。

## 实际数值

[[zhong-jin-gu-shou|中金固收]]以截至2024年12月31日的750日数据计算，市场隐含风险厌恶系数为50.3x。该数值越高，表示市场整体的风险偏好越低。

## 作用

Lambda直接影响先验收益率水平——乘以协方差矩阵与市值权重的乘积后加上无风险利率，即得各资产的市场均衡先验预期收益率。当效用最大化函数中的风险厌恶系数等于市场隐含值时，资产权重恰好为市值权重。