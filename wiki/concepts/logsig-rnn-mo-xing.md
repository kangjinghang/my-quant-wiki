---
type: concept
title: Logsig-RNN模型
created: 2023-09-08
updated: 2023-09-08
tags: [深度学习, 序列模型, 高频数据, Signature, LSTM]
related: [signature-lu-jing-qian-ming, log-signature-dui-shu-qian-ming, logsig-rnn-yin-zi, signatory-ku, gao-pin-shu-ju-di-pin-yin-zi]
sources: ["[202309081858]基于LogsigRNN的高频数据低频化选股因子机器学习系列之三.md"]
---
# Logsig-RNN模型

## 概述

Logsig-RNN是一种将[[log-signature-dui-shu-qian-ming|Log-signature]]特征提取与循环神经网络（RNN）相结合的混合深度学习架构，由Liao, Lyons, Yang & Ni于2019年提出。该模型专门解决传统RNN处理高频序列时面临的信息丢失问题，在[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频化]]领域有突出表现。

## 架构设计

```
高频数据流 → 分段 → 各段计算Log-signature → 特征序列 → RNN(LSTM) → 输出
```

### 两阶段结构

1. **特征提取部分**：将高密度采样的多维数据流按时间分段，对每个子区间计算截断[[log-signature-dui-shu-qian-ming|Log-signature]]特征。此层无可训练参数，起到固定特征提取与降维作用。
2. **RNN部分**：将Log-signature特征序列输入RNN，建模不同时段特征之间的时序依赖关系。

### 解决的核心问题

传统RNN处理高频数据时只能通过下采样缩短序列长度，导致微观结构信息丢失。Logsig-RNN通过分段Log-signature特征提取实现降维，同时保留每个子区间内的完整路径信息。

## 普适性

Logsig-RNN具有理论上的普适性——可以逼近任何受控微分方程（Controlled Differential Equation）在一定条件下的解。这为其在金融时间序列建模中提供了理论保障。

## 本报告中的具体配置

| 参数 | 设置 |
|---|---|
| 分段数 | 21（按交易日） |
| 输入维度 | 7维数据流 |
| 截断阶数 | 4阶 |
| RNN类型 | LSTM |
| LSTM隐藏层 | 32维，2层 |
| Dropout率 | 0.5 |
| 训练频率 | 每4年滚动重训练 |
| 损失函数 | 负Pearson相关系数（优化IC） |
| 优化器 | Adam（学习率0.001） |

## 性能优势

相比传统RNN的直接高频数据处理：

- **信息保留**：分段Log-signature保留子区间微观结构，下采样则丢弃
- **计算效率**：Log-signature层无可训练参数，降低训练成本
- **序列长度控制**：将超长高频序列压缩为固定长度特征序列