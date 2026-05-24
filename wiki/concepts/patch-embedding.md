---
type: concept
title: Patch Embedding
created: 2025-09-08
updated: 2025-09-08
tags: [深度学习, 时序建模, 特征嵌入]
related: [pegformer-mo-xing, fen-zhong-yin-zi-mo-xing]
sources: ["[202509080930]逐鹿Alpha专题报告二十八分钟因子模型.md"]
---
# Patch Embedding

Patch Embedding是[[pegformer-mo-xing|pegformer]]模型的核心组件，借鉴计算机视觉领域Vision Transformer（ViT）的思想，将长时序数据切分为连续且不重叠的"片段（Patches）"再进行嵌入。

## 方法

1. 将输入的长时序数据（如240分钟）切分为若干个连续且不重叠的片段
2. 每个片段（例如10分钟的数据）通过一个共享的嵌入层被映射为一个高维向量

## 优势

- **降低计算复杂度**：大幅缩短输入序列长度，减轻后续Transformer和GRU模块的计算负担
- **捕捉局部形态**：在初始阶段就能捕捉到如"10分钟内V型反转"之类的局部形态特征，而非逐个时间步处理
- **保留时间结构**：片段间的顺序关系保留了原始时序的结构信息

## 在pegformer中的作用

Patch Embedding是pegformer三层架构的第一层，其输出依次传递给Transformer编码器（全局依赖）和GRU（有序演化），三者协同实现对金融时间序列的全面建模。