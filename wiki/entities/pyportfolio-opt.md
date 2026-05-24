---
type: entity
title: PyPortfolioOpt
created: 2023-04-06
updated: 2023-04-06
tags: [Python库, 投资组合优化, 开源工具, 量化投资]
related: [cvxopt, python-bian-cheng-yu-yan, black-litterman-mo-xing, jun-zhi-fang-cha-mo-xing]
sources: ["[202304061018]国君配置手把手教你实现BlackLitterman模型大类资产配置量化模.md"]
---
# PyPortfolioOpt

## 基本信息

- **类型**：Python开源投资组合优化库
- **文档地址**：https://pyportfolioopt.readthedocs.io/en/latest/
- **编程语言**：[[python-bian-cheng-yu-yan|Python]]

## 功能模块

PyPortfolioOpt主要实现了以下投资组合优化模型和方法：

1. **均值-方差优化（MVO）**：经典的Markowitz[[jun-zhi-fang-cha-mo-xing|均值-方差模型]]求解
2. **[[black-litterman-mo-xing|Black-Litterman模型]]**：包含先验分布计算、观点分布构建、后验分布求解的完整流程
3. **层次风险平价（HRP）**：Marcos de Prado提出的基于聚类的风险平价模型
4. **协方差矩阵估计**：提供样本协方差、指数加权协方差、收缩协方差（Ledoit-Wolf等）多种方法

## 在BL模型中的应用

在国君量化配置团队的BL模型实现中，PyPortfolioOpt承担了以下核心功能：

- 计算市场隐含先验收益（`market_implied_prior_returns`）
- 构建主观观点的信心水平矩阵（`default_omega()`方法和Idzorek方法`idzorek_method()`）
- 计算后验收益和后验协方差矩阵（`bl_returns`、`bl_cov`）
- 提供有效前沿优化接口

## 与其他工具的关系

PyPortfolioOpt底层依赖[[cvxopt|Cvxopt]]等凸优化求解库来求解带约束的二次优化问题，两者配合构成完整的资产配置量化实现工具链。与维基已收录的[[sklearn|sklearn]]（机器学习库）和[[cxoracle|cxOracle]]（数据库驱动）共同丰富了Python量化投资工具生态。