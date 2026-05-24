---
type: entity
title: Cvxopt
created: 2023-04-06
updated: 2023-04-06
tags: [Python库, 凸优化, 数值计算, 开源工具]
related: [pyportfolio-opt, python-bian-cheng-yu-yan]
sources: ["[202304061018]国君配置手把手教你实现BlackLitterman模型大类资产配置量化模.md"]
---
# Cvxopt

## 基本信息

- **类型**：Python凸优化求解库
- **文档地址**：http://cvxopt.org/
- **编程语言**：[[python-bian-cheng-yu-yan|Python]]

## 功能定位

Cvxopt是专门用于求解凸优化问题的Python库，支持线性规划、二次规划、半定规划等多种凸优化问题的数值求解。

## 在资产配置中的应用

在[[guo-jun-liang-hua-pei-zhi-tuan-dui|国君量化配置团队]]的Black-Litterman模型实现中，Cvxopt用于求解带约束的二次优化问题——即在给定股票和商品权重上限（≤10%）及双边换手率限制（≤60%）等约束条件下，求解最大化效用函数的资产配置权重。

Cvxopt作为[[pyportfolio-opt|PyPortfolioOpt]]的底层求解器，两者配合完成从后验收益计算到最终配置权重求解的全流程。