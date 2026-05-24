---
type: concept
title: 一致性相关系数（CCC）
created: 2023-02-02
updated: 2023-02-02
tags: [损失函数, 机器学习, 量化选股, 统计学]
related: [yin-zi-he-cheng-yu-zu-he-you-hua-de-mu-biao-cuo-pei, hua-tai-jin-gong, jun-zhi-yin-zi]
sources: ["[202302020800]华泰金工九坤Kaggle量化大赛有哪些启示.md"]
---
# 一致性相关系数（CCC）

## 定义

一致性相关系数（Concordance Correlation Coefficient, CCC）由Lawrence I-Kuei Lin于1989年在Biometrics期刊发表，用于评估重现性。可视作IC（Pearson相关系数）和MSE（均方误差）的融合，同时兼顾相关性和距离。

## 数学表达

CCC的定义中，分子包含$\rho_{xy}$（即Pearson相关系数/IC），分母包含MSE。直观来看，分子考虑两组数据的相关性，分母对两组数据均值的偏离度进行了惩罚。

Pandit和Schuller（2019）推导了其等价形式，将CCC与MSE建立直接映射关系。

## 作为损失函数的优势

在[[hua-tai-jin-gong|华泰金工]]的中证500指数增强策略测试中：

| 损失函数 | 单因子测试 | 指增组合回测 |
|---------|-----------|-------------|
| MSE | 表现中等 | 表现中等 |
| IC | 表现好 | 表现差 |
| CCC | 表现一般 | **表现最好** |
| 加权CCC | 表现一般 | **表现最好** |

CCC结合了IC和MSE的特点：
- IC衡量全局相关性，但不会侧重个别头部样本
- MSE对极端误差给予较大惩罚，弥补IC弱点
- CCC融合两者，同时学习数据中的共性和个性

## 实际应用

在量化选股中，取CCC的相反数作为损失函数。加权CCC以截面上个股收益率排序进行衰减加权，效果优于等权CCC。加权CCC损失下的指增组合年化超额收益和信息比率均优于对应的MSE和IC损失。
