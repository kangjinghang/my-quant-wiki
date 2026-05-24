---
type: concept
title: LambdaMART算法
created: 2023-10-17
updated: 2023-10-17
tags: [机器学习, 排序算法, GBDT, 梯度提升]
related: [pai-xu-xue-xi, lgbm-ranker, gun-dong-xun-lian]
sources: ["[202310171517]专题报告基于价量数据的排序学习选股模型.md"]
---
# LambdaMART算法

LambdaMART是[[pai-xu-xue-xi|排序学习]]领域的核心算法之一，结合了LambdaRank的梯度函数（lambda）和MART（Multiple Additive Regression Trees，又称GBDT）算法框架。该算法将lambda作为MART中的梯度，使用决策树对梯度进行建模，兼具排序质量优化能力和树模型的强大拟合能力。

## 算法基础：MART（GBDT）

MART是一种迭代的决策树算法，多棵树的累加结果为最终预测结果。核心思想：

1. **残差拟合**：第k棵树拟合目标值与前k-1棵树输出结果的残差
2. **梯度替代**：用负梯度替代残差，每棵树对负梯度进行建模
3. **叶节点更新**：回归树的每个叶节点区域独立更新输出值

## LambdaMART算法流程

1. 对所有训练数据初始化得分函数
2. 依次训练N棵决策树（k=1,2,...,N）：
   - 计算每个样本的lambda梯度值
   - 创建回归树拟合lambda值，划分L个叶节点区域
   - 更新叶节点区域上的输出值
   - 更新得分函数

## 关键特性

- **排序感知**：lambda梯度函数直接融入NDCG等排序评价指标，使模型直接优化排序质量
- **非线性拟合**：树模型能自动捕捉特征间的非线性交互关系
- **鲁棒性**：对异常值和缺失值具有较好的容忍度
- **可扩展性**：可通过调整树的数量、深度、学习率等超参数灵活控制模型复杂度

## 在量化选股中的应用

[[hua-chuang-jin-gong|华创金工]]的选股模型中，[[lgbm-ranker|LGBMRanker]]本质上是LambdaMART思想的高效工程实现，使用LightGBM框架提供的优化技术（如直方图算法、GOSS采样、特征捆绑）加速训练过程。