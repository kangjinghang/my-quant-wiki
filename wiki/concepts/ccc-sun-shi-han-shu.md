---
type: concept
title: CCC损失函数
created: 2024-06-05
updated: 2024-06-05
tags: [损失函数, 深度学习, 一致性相关系数]
related: [risk-attention-mo-xing, shen-du-xue-xi-yin-zi-wa-jue]
sources: ["[202406050810]专题研究基于风险注意力的因子挖掘模型.md"]
---
# CCC损失函数

CCC（Concordance Correlation Coefficient，一致性相关系数）损失函数，用于衡量模型预测值与真实值之间的一致性程度。在[[risk-attention-mo-xing|Risk-Attention模型]]中被用作训练优化的核心损失函数。

## 定义

一致性相关系数评估两个变量偏离完美一致性的程度，同时考虑了：

1. **精确性**（Accuracy）：预测值与真实值的均值偏差
2. **准确性**（Precision）：预测值与真实值的协方差

公式为：ρ_c = (2·ρ·σ_x·σ_y) / (σ_x² + σ_y² + (μ_x - μ_y)²)

其中ρ为Pearson相关系数，σ为标准差，μ为均值。

## 在因子挖掘中的优势

相较于均方误差（MSE）等传统损失函数，CCC损失更适合因子挖掘场景：

- 对**排序关系**的优化优于MSE（因子投资关心排序而非绝对值）
- 对**尺度不敏感**，适应收益率分布的变化
- 鼓励预测值与真实值在方向和幅度上保持一致