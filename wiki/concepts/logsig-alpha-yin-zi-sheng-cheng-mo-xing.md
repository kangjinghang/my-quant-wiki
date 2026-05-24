---
type: concept
title: Logsig-Alpha因子生成模型
created: 2023-11-30
updated: 2023-11-30
tags: [因子选股, 机器学习, Log-signature, 自动化因子挖掘]
related: [log-signature-dui-shu-qian-ming, ri-nei-cheng-jiao-liang-fen-bu-yin-zi, gao-pin-shu-ju-di-pin-yin-zi, dong-bei-zheng-quan-jin-gong-tuan-dui]
sources: ["[202311302200]日内成交量分布因子及LogsigAlpha因子生成因子选股系列之六.md"]
---
# Logsig-Alpha因子生成模型

## 概述

由[[dong-bei-zheng-quan-jin-gong-tuan-dui|东北金工]]团队提出的一种端到端的"序列到因子"生成框架。该模型能够将任意高频序列（如日内成交量序列）自动转化为具有选股能力的低频因子，代表了量化因子挖掘从人工特征工程向算法自动生成的趋势。

## 模型架构

Logsig-Alpha分为两个核心模块：

### 模块一：Log-signature特征提取

- 将原始成交量序列转化为[[log-signature-dui-shu-qian-ming|Log-signature]]特征集
- 使用10阶截断，保留高频序列中绝大部分信息
- 对特征集进行标准化处理（消除数量级差异）

### 模块二：因子正交转化模块（MLP架构）

- 使用多层感知机（MLP）将Log-signature特征转化为基础因子
- 目标：保留因子选股能力的同时降低因子之间的相关性
- 正交转化后的因子进行标准化后等权合成输出

## 损失函数设计

训练损失函数由两部分组成：
- **IC损失**：确保每个基础因子具有选股能力
- **相关性惩罚**：降低基础因子之间的两两相关性

## 实证表现

使用成交量序列构建的Logsig-Alpha-v因子：

| 指标 | 周度因子 | 月度因子 |
|------|----------|----------|
| Rank IC | 7.52% | 9.12% |
| ICIR | 1.24 | 1.34 |
| 五分组多头年化收益 | 20.30% | 17.43% |
| 多空年化收益 | 36.39% | 26.18% |

正交转化后基础因子的平均Rank IC为0.02，两两相关系数均值小于5%。

## 模型优势

1. **信息完整性**：高阶Log-signature保留了序列中的大部分信息，优于人工选择特征
2. **低相关性**：正交转化模块生成的基础因子之间相关性极低
3. **端到端**：从原始序列直接到合成因子，无需人工设计特征
4. **简洁高效**：架构简单，易于操作

## 潜在风险

- **过拟合风险**：MLP正交化模块可能在样本内过度拟合
- **可解释性弱**：相比人工构建的因子（如早盘占比因子），机器学习生成的因子可解释性较差
- **泛化能力不确定**：模型在不同市场环境下的稳健性尚需更长时间验证

## 理论基础

- 基于粗略路径理论（Rough Path Theory）中的Signature和Log-signature数学工具
- 与Fourier变换从频率提取信息不同，Signature从阶数与面积中提取路径/序列信息
- Log-signature是Signature更紧凑的表示，同阶数下信息一致但维数更低

## 在因子挖掘中的定位

Logsig-Alpha代表了一种新的因子挖掘范式：从人工特征工程到算法自动生成。与[[ri-nei-cheng-jiao-liang-fen-bu-yin-zi|人工构造的日内成交量分布因子]]形成互补——人工因子可解释性强但信息覆盖有限，Logsig-Alpha覆盖全面但可解释性弱。两者结合可获得更完整的成交量信息提取。