---
type: concept
title: BERT模型
created: 2022-12-19
updated: 2022-12-19
tags: [NLP, 预训练模型, Transformer, 深度学习]
related: [finbert-mo-xing, adapter-bert-wei-tiao, cls-ceng-bian-ma]
sources: ["[202212190800]华泰金工再探文本FADT选股.md"]
---
# BERT模型

**BERT（Bidirectional Encoder Representation from Transformers）** 是Google于2018年提出的自然语言处理预训练模型，在超过11项NLP任务中刷新记录，标志着NLP进入预训练语言模型时代。

## 核心架构

BERT采用Transformer的**编码器（Encoder）**结构进行多层堆叠，核心组件为**Multi-Head Attention（多头注意力）**模块。多头注意力机制通过多次自注意力计算，提取文本中的多重语义含义。

### 双向理解

BERT的关键创新在于**双向编码**：在预测被遮蔽的词语时，同时利用前后文信息，而非仅采用单向上下文。这使得模型能更完整地理解语句含义。

### 输入表示

每个输入token的表征由三部分构成：
1. **Token Embeddings：** 词语本身的向量表示
2. **Segment Embeddings：** 指示token属于句子A还是句子B
3. **Position Embeddings：** 词语在序列中的位置信息

在输入序列开头插入**[CLS] token**，其对应的最后一层输出可表征整个序列的语义信息（见[[cls-ceng-bian-ma|CLS层编码]]）。

## 预训练任务

### Masked Language Model（MLM）

- 以15%概率随机选中某个token位置
- 80%概率替换为[MASK]，10%替换为随机token，10%保持不变
- 用该位置输出向量预测原始token

### Next Sentence Prediction（NSP）

- 50%概率句子B是句子A的下一句（IsNext）
- 50%概率句子B是随机选取的句子（NotNext）
- 用[CLS]输出向量进行二分类预测

两个任务的损失函数相加作为总体预训练损失。

## 在量化投资中的应用

BERT的金融领域变体[[finbert-mo-xing|FinBERT]]被[[hua-tai-jin-gong|华泰金工]]用于[[wen-ben-fadt-xuan-gu|文本FADT选股]]框架，将分析师研报编码为语义向量，配合[[adapter-bert-wei-tiao|Adapter-BERT微调]]实现参数高效微调。
