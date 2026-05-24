---
type: concept
title: Adapter-BERT微调
created: 2022-12-19
updated: 2022-12-19
tags: [参数高效微调, NLP, BERT, 深度学习]
related: [bert-mo-xing, finbert-mo-xing, wen-ben-fadt-xuan-gu]
sources: ["[202212190800]华泰金工再探文本FADT选股.md"]
---
# Adapter-BERT微调

**Adapter-BERT** 是2019年发表于机器学习顶级会议ICML的参数高效微调技术，在几乎不影响模型微调性能的前提下，将[[bert-mo-xing|BERT]]系列模型的待训练参数量从超过1亿降至约300万（约原参数量的3%）。

## 技术原理

在BERT的每个Transformer层内添加两个轻量**Adapter模块**（位于全连接层之后），每个Adapter模块包含：

1. **下采样全连接层：** 将高维特征映射到低维空间
2. **上采样全连接层：** 将低维特征映射回高维空间
3. **残差连接：** 将输入直接加到输出上，保证信息流通

### 微调策略

- **仅训练** Adapter模块内的参数（绿色模块）
- **冻结** 原始Transformer的多头注意力层和全连接层参数（灰色模块）
- Adapter模块内的参数远少于原始Transformer层参数

## 在FADT选股中的应用

在[[wen-ben-fadt-xuan-gu|文本FADT选股]]框架中，使用Adapter-BERT技术对[[finbert-mo-xing|FinBERT]]进行微调：

- 微调数据：万得新闻舆情标注数据（2015-2017年，14.8万条）
- 微调后分类准确率：训练集97.4%，验证集95.2%
- 训练50轮后损失函数明显收敛
- 显著降低GPU显存需求和训练时间

## 工程意义

Adapter-BERT使得在有限计算资源下对大型预训练模型进行场景化微调成为可能，对于量化投资研究中的快速实验迭代具有重要实用价值。
