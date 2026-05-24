---
type: concept
title: Word2Vec
created: 2022-12-18
updated: 2022-12-18
tags: [NLP, 词向量, Mikolov, 迁移学习]
related: [ci-xiang-liang-yu-ci-qian-ru, nlp-fa-zhan-zong-shu, qian-yi-xue-xi]
sources: ["[202212181100]华泰金工NLP综述勾勒AI语义理解的轨迹.md"]
---
# Word2Vec

Mikolov（2013）提出的轻量级词向量训练模型，是NLP发展第二阶段的核心代表，开启了[[qian-yi-xue-xi|迁移学习]]在NLP中的大规模应用。

## 两组模型

### CBOW（Continuous Bag-of-Words）
- **任务：** 根据上下文预测中心词
- **结构：** 仅输入层和输出层（无隐藏层），上下文词向量求和（或求平均）后直接连到输出层
- **特点：** 丢弃了语境内的词序信息（"Continuous"的来源）；顺序遍历语料（"Bag-of-Words"的来源）

### Skip-gram
- **任务：** 根据中心词预测上下文
- **结构：** 与CBOW对称，损失函数为上下文C个损失之和
- **参数量：** 两组模型参数量均为2m|V|，与上下文词数量无关

## 两大优化算法

### 层次Softmax（Hierarchical Softmax）
将输出层设计为哈夫曼树，词频较高的词处于浅层，将softmax的O(|V|)复杂度降为O(log|V|)。

### 负采样（Negative Sampling）
NCE的简化版本，用随机负采样替代哈夫曼树，大幅提高性能。对给定词w，从词典中按频率加权采样负样本，频率越高的词被采为负样本的概率越大。

## 同期模型

| 模型 | 特点 |
|------|------|
| **GloVe** (2014) | 基于全局词汇共现统计信息学习词向量，结合统计信息与局部上下文窗口的优点 |
| **fastText** (Facebook) | 引入字符级n-gram（如"apple"→"app","ppl","ple"），改善低频词和词库外单词表示；有监督模型 |

## 历史意义

Word2Vec的贡献远超"给词语赋予向量"：
1. **开启迁移学习范式：** 预训练词向量初始化模型第一层成为业内默认做法
2. **信息利用效率倍增：** 从每个任务独立训练到共性知识迁移
3. **为第三阶段奠基：** 静态词向量的局限性（上下文无关）直接催生了ELMo、BERT等动态模型