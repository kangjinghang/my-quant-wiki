---
type: concept
title: GRU（门控循环单元）
created: 2023-12-09
updated: 2026-05-23
tags: [深度学习, 循环神经网络, 时序建模, 因子合成]
related: [quan-pin-duan-rong-he-xuan-gu-mo-xing, duo-ren-wu-xue-xi, hua-tai-jin-gong, risk-attention-mo-xing, shen-du-xue-xi-yin-zi-wa-jue]
sources: ["[202312090900", "[202406050810"]华泰金工基于全频段量价特征的选股模型.md", "[202406050810]专题研究基于风险注意力的因子挖掘模型.md"]
---
# GRU（门控循环单元）

## 概述

门控循环单元（Gated Recurrent Unit, GRU）是一种循环神经网络（RNN）变体，由Cho等人于2014年提出。GRU通过重置门和更新门两个门控机制控制信息的流动，有效解决了传统RNN的梯度消失问题，能够捕捉序列数据中的长期依赖关系，在保持LSTM时序建模能力的同时大幅简化了网络结构。

参考文献：Cho K, Van Merriënboer B, Gulcevre C, et al. Learning phrase representations using RNN encoder-decoder for statistical machine translation[J]. arXiv preprint arXiv:1406.1078, 2014.

## 在量化投资中的应用

### 1. 华泰金工全频段融合选股模型

在[[hua-tai-jin-gong|华泰金工]]的[[quan-pin-duan-rong-he-xuan-gu-mo-xing|全频段融合选股模型]]中，GRU被用作核心时序建模组件，承担两个关键角色：

#### 高频因子合成

GRU接收27个预处理后的高频因子作为输入，通过时序建模捕捉因子间非线性关系和时序规律，输出对未来10个交易日收益率的预测。模型结构包括GRU层→批标准化层（BN）→全连接层（FC）→Sigmoid激活函数。

#### 低频多任务学习

在[[duo-ren-wu-xue-xi|多任务学习]]框架中，日K线、周K线、月K线三种频率数据通过**同一个GRU模块**提取时序信息，实现[[ying-can-shu-gong-xiang|硬参数共享]]和知识迁移。

### 2. Risk-Attention因子挖掘模型

在[[risk-attention-mo-xing|Risk-Attention模型]]中，GRU负责从30天OHLCV行情数据中提取时序量价特征，其输出作为跨注意力机制中的V（值）向量。具体流程为：

1. **输入**：每只股票过去30个交易日的开高低收成交量（OHLCV）数据
2. **处理**：GRU沿时间维度提取特征，捕捉价格和成交量的时序模式
3. **输出**：每只股票的量价特征向量，作为注意力传播的信息载体

#### 时序-空间融合的意义

GRU提取的是单只股票的**时序维度**特征，而注意力机制实现的是**跨股票空间维度**的信息传播。二者的结合使模型能够同时利用"个股历史行情规律"和"关联股票的当期行为"两方面的信息，这是Risk-Attention模型相对于纯时序模型（Raw GRU）的核心优势来源。

## 与其他方法的比较

在因子合成任务中，GRU深度学习模型的表现显著优于传统线性方法：

| 合成方法 | 效果 |
|---------|------|
| 等权合成 | 基线水平 |
| ICIR加权 | 优于等权 |
| GRU深度学习 | 全面领先，能捕捉时序和非线性规律 |

## 技术优势

1. **时序建模能力**：捕捉因子值的时序变化规律
2. **非线性映射**：学习因子间的复杂交互关系
3. **端到端训练**：因子合成与预测目标联合优化
4. **参数共享**：在多任务框架中实现跨频率知识迁移
5. **结构简洁**：相比LSTM参数更少，训练效率更高