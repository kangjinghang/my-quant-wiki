---
type: concept
title: 跨注意力机制
created: 2024-06-05
updated: 2024-06-05
tags: [注意力机制, Transformer, 深度学习, 因子挖掘]
related: [risk-attention-mo-xing, gru-men-kong-xun-huan-dan-yuan, dfq-2020-yin-zi-feng-xian-mo-xing]
sources: ["[202406050810]专题研究基于风险注意力的因子挖掘模型.md"]
---
# 跨注意力机制

Transformer架构中的注意力变体。在自注意力中，Q、K、V均来自同一数据源；在跨注意力中，K和V来自一个数据源，Q来自另一个数据源（或Q和K同源而V异源）。

## 在Risk-Attention中的创新应用

[[risk-attention-mo-xing|Risk-Attention模型]]对跨注意力机制进行了创新性的改编：

- **Q和K**：均源自[[dfq-2020-yin-zi-feng-xian-mo-xing|DFQ-2020]]截面风险因子经不同线性变换
- **V**：源自[[gru-men-kong-xun-huan-dan-yuan|GRU]]从30天OHLCV行情中提取的量价时序特征

这种设计的核心直觉是：**风险特征决定了"谁关注谁"（关联结构），量价特征则是"传播什么"（信息内容）**。

## 加性注意力 vs 乘性注意力

报告系统化比较了两种注意力机制：

| 维度 | 加性注意力（GAT） | 乘性注意力（Transformer） |
|------|-------------------|--------------------------|
| 权重计算 | 拼接+线性变换+激活 | QK点积+Softmax |
| 代表模型 | 图注意力网络（GAT） | Transformer |
| 并行效率 | 较低 | 高效 |
| 理论优势 | 考虑特征综合信息 | 天然刻画相关性 |
| 应用验证 | 较少 | NLP/CV大量验证 |

两者在获得关联权重后的传播逻辑完全一致——节点特征V在关联矩阵上传播、聚合和更新，本质都是图论中的信息传递。