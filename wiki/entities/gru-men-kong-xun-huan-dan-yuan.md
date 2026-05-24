---
type: entity
title: GRU（门控循环单元）
created: 2025-07-27
updated: 2025-07-27
tags: [深度学习, 循环神经网络, 时序建模]
related: [dbd-gru-mo-xing, gun-dong-xun-lian-kuang-jia]
sources: ["[202507271017]因子切割论与深度学习的结合应用开源金工.md"]
---
# GRU（门控循环单元）

GRU（Gated Recurrent Unit，门控循环单元）是一种改进的循环神经网络（RNN），通过两个门控机制（更新门和重置门）动态控制信息流动，在处理序列数据（如时间序列、文本）时表现良好。

## 在量化投资中的应用

在[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]的因子研究中，GRU被用作时序信息提取的核心组件：

### 基线GRU模型

将切割指标与切割对象作为特征直接输入单一GRU网络，提取时序信息后输出预测因子。在[[dbd-gru-mo-xing|DBD-GRU模型]]研究中作为基线模型对比。

### DBD-GRU中的GRU

在[[dbd-gru-mo-xing|DBD-GRU模型]]中，两个独立的GRU分支（`GRU_high`和`GRU_low`）分别处理经[[qie-ge-zhi-biao-sheng-cheng-yan-ma|切割掩码]]筛选后的高低两组数据，取最后时间步的输出差异作为因子。

## 关键参数设定

在开源金工的实证中，GRU模型的标准参数为：
- 隐藏层维度：64
- 层数：2
- Dropout率：0.5
- 学习率：0.001
- 批次大小：1024

## 与LSTM的关系

GRU是LSTM（长短期记忆网络）的简化变体，将遗忘门和输入门合并为更新门，参数量更少、训练效率更高，在许多时序任务上性能与LSTM相当。
