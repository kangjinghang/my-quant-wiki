---
type: entity
title: MSCI Barra (CNE5/CNE6)
created: 2022-09-23
updated: 2022-09-23
tags: [风险模型, MSCI, Barra, 多因子模型]
related: [duo-yin-zi-mo-xing-fen-lei, alpha-yin-zi-yu-beta-yin-zi, yin-zi-jian-yan-liu-cheng]
sources: ["[202209231631]因子模型理论与实践及因子检验的实证因子选股系列之一.md"]
---
# MSCI Barra (CNE5/CNE6)

## 基本信息

MSCI Barra模型是全球最著名的结构化多因子风险模型，CNE5与CNE6是针对中国股权市场的定制版本。该模型将因子暴露直接取标准化后的因子值，通过截面回归得到因子收益，是业界多因子风险管理的标杆工具。

## CNE6因子体系

CNE6模型包含以下因子层级：

**一级风格因子（9个）：**
- 规模因子（Size）
- 波动率因子（Volatility）
- 流动性因子（Liquidity）
- 估值因子（Value）
- 质量因子（Quality）
- 动量因子（Momentum）
- 成长因子（Growth）
- 分红因子（Dividend Yield）
- 情绪因子（Sentiment）

**其他因子：**
- 国家因子
- 行业因子

## 在研究中的角色

在[[dong-bei-jin-gong-wang-qi-tuan-dui|东北金工]]的研究框架中，[[msci-barra-cne5-cne6|Barra模型]]被定位为[[duo-yin-zi-mo-xing-fen-lei|Barra类型多因子模型]]的典型代表，与Fama-French类型模型形成对照。Barra模型对数据质量要求较高，但反映的因子暴露值更为精确，因此常被用于风险管理与因子选股实践。

## 主要应用

1. **风险预测**：估算资产收益率的协方差矩阵
2. **组合优化**：在风险限制条件下寻找最优权重
3. **业绩归因**：对投资组合表现进行多维度归因分析
4. **风险管理**：通过限制特定因子暴露进行风险控制