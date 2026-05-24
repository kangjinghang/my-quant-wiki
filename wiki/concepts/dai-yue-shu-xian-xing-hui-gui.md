---
type: concept
title: 带约束线性回归
created: 2020-11-08
updated: 2020-11-08
tags: [回归分析, 量化方法, Python, 约束优化]
related: [zhuan-zhai-ji-jin-feng-ge-fen-jie, scipy, cl-gui-yin-mo-xing]
sources: ["[202011081425]中金固收固收转债基金的风格分解与Python实现201108.md"]
---
# 带约束线性回归

## 定义

带约束线性回归是[[zhuan-zhai-ji-jin-feng-ge-fen-jie|转债基金风格分解]]中使用的核心统计方法，在普通最小二乘回归基础上加入参数约束条件，确保回归结果符合金融逻辑。

## 模型设定

基金超额收益对各风格指数收益进行回归：

$$R_t - R_m = \alpha + \sum_i \beta_i (R_{si} - R_m) + \epsilon$$

其中$R_t$为基金收益，$R_m$为转债指数收益，$R_{si}$为第$i$个风格指数收益。

## 约束条件

1. **$\beta_i \geq 0$（所有beta非负）** — 基金不应在某风格上有负暴露（做空风格与实际不符）
2. **$\sum \beta_i \leq 140\%$（总beta上限）** — 对应开放式基金的最高仓位限制
3. **$\beta_{EQ} \leq 20\%$（股票beta上限）** — 二级债基股票仓位合同上限

## 技术实现

使用[[scipy|scipy]]的`scipy.optimize.leastsq`函数实现。约束条件通过在残差函数中添加惩罚项实现——当参数违反约束时，残差函数返回极大值迫使优化器回到可行域。

核心函数：
- `constrainReg`：带约束回归主函数，输入风格指数收益矩阵和基金超额收益序列，输出各风格beta和alpha
- `makeVariance`：辅助函数，用于制造方差矩阵

## 与普通回归的区别

普通OLS回归（如[[cl-gui-yin-mo-xing|CL模型]]中使用[[sklearn|sklearn]]的线性回归）无法处理参数约束，可能产生负beta或超额加总超过100%等不符合金融常识的结果。带约束回归通过优化方法确保结果的经济合理性。