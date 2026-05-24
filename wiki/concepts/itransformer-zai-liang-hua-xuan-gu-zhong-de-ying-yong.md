---
type: concept
title: "iTransformer与Crossformer在量化选股中的应用"
created: 2025-03-25
updated: 2025-03-25
tags: [Transformer, iTransformer, Crossformer, 深度学习, 变量间注意力]
related: [gao-pin-liang-jia-xuan-gu-mo-xing, bian-liang-jian-zhu-yi-li, hua-tai-jin-gong]
sources: ["[202503252259]华泰金工多角度改进高频量价选股模型.md"]
---
# iTransformer与Crossformer在量化选股中的应用

## 定义

[[hua-tai-jin-gong|华泰金工]]将iTransformer（2024年ICLR）和Crossformer（2023年ICLR）两类前沿时间序列预测模型引入高频量价选股，核心创新在于引入[[bian-liang-jian-zhu-yi-li|变量间注意力]]机制，提升对高频因子间交互关系的建模能力。

## iTransformer（反转Transformer）

发表于2024年ICLR，核心思想是将时间序列维度反转：
- 将每个变量的时间序列嵌入为独立的token
- 通过自注意力机制捕捉变量间（而非时间位置间）的相关性
- 利用前馈网络学习每个变量的非线性表示

优势：避免了传统Transformer处理长序列时性能下降和计算爆炸的问题。

## Crossformer

发表于2023年ICLR，核心创新在于同时捕捉跨时间和跨维度的依赖关系：
- **维度分段嵌入（DSE）**：将每个变量的时间序列分段嵌入为2D向量数组
- **两阶段注意力（TSA）**：分别捕捉时间维度和变量维度上的依赖关系
- **分层编码器-解码器**：利用不同尺度的信息进行预测

## 量化选股中的表现

在[[gao-pin-liang-jia-xuan-gu-mo-xing|高频量价选股模型]]中的应用结果表明：

| 模型 | RankIC | RankICIR | TOP信息比率 |
|------|--------|----------|------------|
| Transformer | 基准 | 基准 | 基准 |
| iTransformer | 略低 | 更优 | 更优 |
| Crossformer | 更优 | 更优 | 更优 |
| 三模型集成 | 最优 | 最优 | 最优 |

三类模型等权集成后的复合因子表现最优，说明不同架构的模型能捕捉互补信息。

## 理论意义

传统Transformer在时间位置维度上建模注意力，适用于自然语言处理中的序列依赖。但在多变量时间序列预测中，变量间的交互关系可能比时间位置间的关系更重要。iTransformer和Crossformer将注意力转移到变量维度，是对Transformer在金融领域应用的重要方法论创新。
