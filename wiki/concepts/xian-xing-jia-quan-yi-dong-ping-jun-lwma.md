---
type: concept
title: 线性加权移动平均（LWMA）
created: 2022-10-30
updated: 2022-10-30
tags: [技术分析, 通道技术, 移动平均, 国泰君安]
related: [jia-ge-zhong-shu, tong-dao-ji-shu]
sources: ["[202210301551]国君配置通道技术的技术构件中枢和带宽通道技术面面观系列之02.md"]
---
# 线性加权移动平均（LWMA）

## 定义

线性加权移动平均（Linear Weighted Moving Average, LWMA）是最通用的[[jia-ge-zhong-shu|价格中枢]]稳定权重模型。所有其他线性稳定权重模型均可视为LWMA的特例。

## 数学表达

LWMA本质上是价格序列与一个固定权重核的卷积运算。权重核的具体形式决定了不同的移动平均变体：
- **简单移动平均（SMA）**：等权重LWMA
- **指数移动平均（EMA）**：指数衰减权重LWMA
- **Wilders平滑**：特殊衰减系数的EMA
- **三角移动平均（TMA）**：三角形权重核LWMA
- **End-point移动平均（EPMA）**：线性回归权重LWMA
- **Hull移动平均（HMA）**：WMA差分组合，引入负权重

## 统一框架意义

LWMA作为统一框架的价值在于：所有线性稳定权重模型可以在同一数学语言下进行对比分析，权重的不同配置对应着时滞-平滑的不同权衡。特别是[[fu-shu-quan-zhong-yu-dong-liang-dui-chong|负数权重]]的出现，正是在LWMA框架下通过特定权重配置引入动量信息的表现。

## 研究来源

本概念在[[guo-tai-jun-an-pei-zhi-tuan-dui|国泰君安配置团队]]的通道技术面面观系列第02篇中作为中枢分类的统一框架被系统阐述。