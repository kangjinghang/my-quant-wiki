---
type: concept
title: Log-signature（对数签名）
created: 2023-09-08
updated: 2026-05-23
tags: ["数学工具", "特征提取", "粗糙路径理论", "降维", "深度学习", "粗略路径理论", "机器学习"]
related: [signature-lu-jing-qian-ming, logsig-rnn-mo-xing, signatory-ku, logsig-alpha-yin-zi-sheng-cheng-mo-xing, signatory, gao-pin-shu-ju-di-pin-yin-zi]
sources: ["[202309081858", "[202311302200"]基于LogsigRNN的高频数据低频化选股因子机器学习系列之三.md", "[202311302200]日内成交量分布因子及LogsigAlpha因子生成因子选股系列之六.md"]
---
# Log-signature（对数签名）

## 概述

Log-signature（对数签名）是粗略路径理论（Rough Path Theory）中的核心数学工具，用于提取路径或序列的阶数与面积特征。它是[[signature-lu-jing-qian-ming|Signature（路径签名）]]的对数李代数表示：两者在信息上完全等价（一一对应），但Log-signature在相同截断阶数下维数更低，起到天然的降维作用。Log-signature将原始序列转化为一个特征集，该特征集包含原始序列中的所有信息。

## 核心性质

### 关键特性

1. **信息完备性**：高截断阶数的Log-signature保留了序列中绝大部分信息，与Signature在相同阶数下信息含量一致
2. **紧凑表示（降维效果）**：相同截断阶数下，Log-signature的维数显著低于Signature，计算效率更高，减少计算成本
3. **稀疏稳健性**：对稀疏样本数据（如缺失数据）的处理更为稳健，经验上比Signature更稳健——这在实际金融数据（停牌、交易时间不统一等）中具有重要意义
4. **变长适应**：擅于处理可变长度或不均匀的长序列数据
5. **必须搭配非线性模型**：由于不具有普适性（universality），Log-signature不能像Signature那样仅用线性模型，必须与非线性模型（如LSTM）结合使用

### 与Signature的对比

| 性质 | Signature | Log-signature |
|---|---|---|
| 信息量 | 路径特征全集 | 与Signature等价 |
| 维数 | 较高 | 同阶下更低 |
| 普适性（universality） | 有（搭配线性模型即可） | 无（必须搭配非线性模型） |
| 缺失数据/稀疏稳健性 | 一般 | 经验上更稳健 |
| 序列长度适应性 | 可处理不等长 | 可处理不等长 |

### 与Fourier变换的区别

- Fourier变换从**频率**中提取信息
- Signature/Log-signature从**阶数与面积**中提取路径/序列信息

## 数学背景

Log-signature通过李代数（Lie algebra）的对数映射从Signature获得，利用Baker-Campbell-Hausdorff公式进行计算。截断后的Log-signature位于截断张量代数的李子代数中。

## 在量化投资中的应用

### Logsig-RNN模型

Log-signature是[[logsig-rnn-mo-xing|Logsig-RNN模型]]的核心组件：

- 将循环神经网络（RNN）与Log-signature相结合
- 将每个子区间的数据流计算4阶截断Log-signature特征
- 作为固定（无可训练参数）的特征提取层
- 将高维高频数据流压缩为等维特征序列，输入RNN
- 通过时间维度降维和序列局部结构提取提升RNN表现，更适用于处理高频序列

### Logsig-Alpha因子生成

在[[logsig-alpha-yin-zi-sheng-cheng-mo-xing|Logsig-Alpha因子生成模型]]中，Log-signature作为第一模块，将日内成交量序列转化为特征集。使用10阶截断，通过[[signatory|Signatory]]库进行计算。

## 其他应用领域

- 美国GDP增长即时预测（优于纽约联储动态因子模型）
- 原油价格预测
- 序列生成任务（Sig-WGAN框架）
- 分布相似性度量（GAN生成数据评估）

## 计算工具

[[signatory|Signatory]]库（Python）：Kidger和Lyons开发，支持CPU和GPU上的可微分计算，已在ICLR 2021发表。

## 参考文献

- Chevyrev, I. & Kormilitzin, A. "A Primer on the Signature Method in Machine Learning" (2016)
- Liao, S. "Log signatures in machine learning" PhD thesis (2022)
- Liao, S., Lyons, T., Yang, W. & Ni, H. "Learning stochastic differential equations using RNN with log signature features" (2019)