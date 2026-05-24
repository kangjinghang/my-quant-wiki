---
type: concept
title: 提升树机器学习因子加权
created: 2022-06-01
updated: 2022-06-01
tags: [机器学习, 因子加权, XGBoost, LightGBM]
related: [zu-he-you-hua-ce-shi, guo-jun-liang-hua-pei-zhi-tuan-dui]
sources: ["[202206011737]国君配置基于PEAD效应的超预期因子选股效果如何权益配置因子研究系列01.md"]
---
# 提升树机器学习因子加权

## 定义

提升树机器学习因子加权是指使用基于决策树的梯度提升框架（如XGBoost、LightGBM、CatBoost）替代传统线性加权方法，将因子库中的大量因子作为特征输入，预测股票下期超额收益的因子合成方式。

## 核心优势

与传统分组打分、线性加权方法相比，提升树模型可以学习因子与下期收益之间的**非线性关系**，预测效果更好。此外，该方法避免了人工设定因子加权方式的偏见，能够自动发现因子间的交互效应。

## XGBoost

XGBoost（eXtreme Gradient Boosting）由华盛顿大学陈天奇开发，是目前使用最多的大规模并行开源Boosting tree工具包。在数据科学竞赛（Kaggle）中广泛使用，支持Hadoop、Dask等分布式环境。

## LightGBM

LightGBM（Light Gradient Boosting Machine）由微软亚洲研究院开源，相对XGBoost的主要改进包括：基于Histogram的决策树算法、直方图做差加速、单边梯度采样GOSS、互斥特征捆绑算法、直接支持类别特征、带深度限制的Leaf-wise叶子生长策略。实验数据显示，LightGBM比XGBoost快近10倍，内存占用约1/6。

## 在超预期因子研究中的定位

[[guo-jun-liang-hua-pei-zhi-tuan-dui|国君量化配置团队]]在本报告中提及提升树模型作为一种先进的因子加权替代方案，但主体回测仍采用等权加权方式。这表明机器学习因子加权在国内券商量化研究中已被纳入方法论视野，但传统线性加权仍因其简洁性和可解释性而被优先采用。