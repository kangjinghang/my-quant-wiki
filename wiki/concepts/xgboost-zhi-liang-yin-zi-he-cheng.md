---
type: concept
title: XGBoost质量因子合成
created: 2024-12-05
updated: 2024-12-05
tags: [机器学习, XGBoost, 质量因子, 因子合成, 剩余收益模型]
related: [zhi-liang-yin-zi, ji-ben-mian-liang-hua]
sources: ["[202412051505]华泰金工基本面量化的当下和未来因子篇.md"]
---
# XGBoost质量因子合成

## 概述

Chen、Ke和Zhao（2024）在论文《Enhancing Firm Quality Measurement Using Machine Learning》中提出使用XGBoost算法合成质量因子，论证了机器学习方法在预测公司真实质量和构建选股策略中的有效性。

## 预测目标

在剩余收益估值模型（RIM）中，**未来已实现的剩余收益的累计折现可视作真实公司质量**，以此作为机器学习模型的预测目标（标签）。

## 特征工程

三组特征分别训练XGBoost模型：
1. **XGBoost-19m**：Asness等（2019）基于RIM推导的19个质量特征（填充缺失值）
2. **XGBoost-DuPont**：杜邦拆解中的8个比率类特征
3. **XGBoost-1272m**：过去4个年度的318个原始会计指标，共1272个特征

基线模型为线性回归RL-19。

## 核心发现

1. **XGBoost-19m优于RL-19**：机器学习能提升预测公司真实质量的效果
2. **XGBoost-19m与XGBoost-1272m表现无显著差异**：使用海量原始特征进行数据挖掘无额外提升
3. **均优于XGBoost-DuPont**：基于RIM构建的特征优于基于杜邦拆解构建的特征
4. **质量变化量因子有效**：以XGBoost-19m预测的公司质量变化量作为因子，与BP双重排序构建的多空组合收益优于Asness等（2019）的等权合成因子

## 方法论启示

- 理论驱动的特征工程优于数据驱动的海量特征挖掘
- 机器学习方法在质量因子合成中具有实证优势
- 因子合成的预测目标选择至关重要