---
type: concept
title: Eigenfactor调整
created: 2024-01-29
updated: 2024-01-29
tags: [风险模型, 协方差矩阵, 特征分解]
related: [xie-fang-chai-ju-zhen-tiao-zheng-fang-fa, ke-zhuan-zhai-feng-xian-mo-xing]
sources: ["[202401291910]可转债风险模型构建与应用可转债量化系列之二.md"]
---
# Eigenfactor调整

[[xie-fang-chai-ju-zhen-tiao-zheng-fang-fa|协方差矩阵调整方法]]中的关键步骤，通过特征分解识别并修正对特征组合波动的系统性预测偏误。

## 问题发现

Menchero, Wang, and Orr (2011)发现样本协方差矩阵存在系统性偏误：

- **低方差特征组合**：偏误统计量显著大于1，真实波动被**低估**
- **高方差特征组合**：偏误统计量小于1，真实波动被**高估**
- 这种偏差与组合方差呈负相关

## 调整方法

1. 对经Newey-West调整的协方差矩阵进行特征分解
2. 构建特征组合，观察其[[pian-wu-tong-ji-liang|偏误统计量]]
3. 通过蒙特卡洛模拟（M=1000次，T=63个交易日）估计偏差
4. 修正协方差矩阵

## 参数设置

- 经验系数a=1.4（与Barra USE4一致）
- K=36（因子个数）

## 效果

在可转债风险模型中，调整后特征组合的偏误统计量全部降至1.5以下，偏离程度显著改善。

## 理论意义

现实中投资者通常通过优化构建组合（如最小化方差），这些组合恰好是偏差最大的特征组合。因此Eigenfactor调整对实际投资应用至关重要。