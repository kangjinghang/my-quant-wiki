---
type: entity
title: Signatory库
created: 2023-09-08
updated: 2023-09-08
tags: [工具, Python库, 深度学习, Signature, PyTorch]
related: [signature-lu-jing-qian-ming, log-signature-dui-shu-qian-ming, logsig-rnn-mo-xing, python-bian-cheng-yu-yan]
sources: ["[202309081858]基于LogsigRNN的高频数据低频化选股因子机器学习系列之三.md"]
---
# Signatory库

## 概述

Signatory是一个基于PyTorch的Python库，提供可微分的Signature和Log-signature计算功能，支持CPU和GPU运算。由Patrick Kidger与Terry Lyons开发，在国际学习表征会议（ICLR）上发表。

## 核心功能

1. **Signature计算**：对多维时间序列路径计算截断Signature特征
2. **Log-signature计算**：计算路径的对数签名特征，维数更低
3. **可微分**：支持反向传播，可直接嵌入深度学习模型
4. **GPU加速**：支持在GPU上高效计算

## 在量化投资中的应用

[[dong-bei-zheng-quan-jin-gong-zu|东北金工]]团队在本报告中使用Signatory作为核心计算工具：

- 计算4阶截断Signature特征用于构建Sig_week因子
- 计算4阶截断Log-signature特征作为[[logsig-rnn-mo-xing|Logsig-RNN]]模型的输入层
- Log-signature层无待优化参数，作为固定的特征提取器

## 技术特点

- 计算效率高，适合大规模股票池的批量计算
- 可微分特性使其能无缝嵌入PyTorch深度学习流程
- 支持不等长序列处理

## 参考文献

Kidger, P. & Lyons, T. "Signatory: differentiable computations of the signature and logsignature transforms, on both CPU and GPU" ICLR 2021. GitHub: patrick-kidger/signatory