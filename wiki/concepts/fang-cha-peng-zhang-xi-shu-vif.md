---
type: concept
title: 方差膨胀系数（VIF）
created: 2020-11-10
updated: 2020-11-10
tags: [统计检验, 共线性, 因子评估, Barra]
related: [barra-cne5-mo-xing, zhong-yin-liang-hua-tuan-dui]
sources: ["[202011101842]有关Barra中国权益CNE5模型的思考下公众号.md"]
---
# 方差膨胀系数（VIF）

## 定义

方差膨胀系数（Variance Inflation Factor，VIF）是衡量多元回归模型中自变量之间共线性程度的统计指标。

## 计算方法

对每个因子i，用其他N个因子对其进行回归解释，计算拟合优度R²(i)，则：

$$VIF(i) = \frac{1}{1 - R^2(i)}$$

其中R²(i)为第i个因子被其他所有因子解释的拟合优度。

## 判断标准

- **VIF < 5**：共线性不严重，模型可接受
- **VIF > 5**：存在较严重的共线性问题，需要处理

## 在Barra模型评估中的应用

在[[barra-cne5-mo-xing|Barra CNE5模型]]的评估框架中，VIF是四大核心评估指标之一（因子共线性检验）：

- [[zhong-yin-liang-hua-tuan-dui|中银量化团队]]复制的CNE5中，10个风格因子的VIF均值为2.0
- [[msci|MSCI]]官方披露的风格因子VIF均值为1.7
- 两者均远低于5的阈值，表明风格因子之间不存在严重共线性问题

## 与因子评估体系的关联

VIF是[[barra-cne5-mo-xing|Barra CNE5模型]]四大评估指标中的第三个，与因子解释力显著性（|t|均值）、因子解释力稳健性（|t|>2占比）、[[fei-zhong-xin-hua-ni-he-you-du|调整后拟合优度]]共同构成完整的多因子模型评估框架。