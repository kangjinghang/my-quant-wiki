---
type: concept
title: NLP发展综述（三阶段框架）
created: 2022-12-18
updated: 2022-12-18
tags: [NLP, 综述, 深度学习, 语言模型]
related: [ci-xiang-liang-yu-ci-qian-ru, transformer-jia-gou, yu-xun-lian-yu-yan-mo-xing, qian-yi-xue-xi, bert-mo-xing]
sources: ["[202212181100]华泰金工NLP综述勾勒AI语义理解的轨迹.md"]
---
# NLP发展综述（三阶段框架）

[[hua-tai-jin-gong|华泰金工]]提出的NLP发展三阶段论，将自然语言处理的历史演进划分为三个具有鲜明特点的阶段，[[qian-yi-xue-xi|迁移学习]]思想从萌芽到极致贯穿始终。

## 第一阶段：传统统计语言模型（~2012）

**特征：** 各类词语和句子的表征方法层出不穷，没有哪种模型占据绝对优势。

| 模型 | 核心贡献 | 主要缺陷 |
|------|---------|---------|
| N-gram | 按链式法则将句子拆解为条件概率，简单有效 | 无法建模长程依赖，无法表征词间相似性 |
| NNLM (Bengio 2003) | 首次引入深度学习，产生[[ci-xiang-liang-yu-ci-qian-ru|词向量]]副产物 | 训练开销巨大（40 CPU，3周+） |
| RNNLM (Mikolov 2010) | 使用RNN迭代建模全部上文信息 | RNN训练效率仍有限 |

**关键过渡：** NNLM→LBL→C&W→RNNLM，十年间的研究方向是对NNLM的改进和工程优化。

## 第二阶段：Word2Vec词向量时代（2013~2017）

**特征：** [[ci-xiang-liang-yu-ci-qian-ru|词嵌入]]技术成为标配，[[qian-yi-xue-xi|迁移学习]]思想崭露头角。

| 模型 | 核心贡献 |
|------|---------|
| Word2Vec (Mikolov 2013) | CBOW/Skip-gram + 层次Softmax/负采样，大规模训练成为现实 |
| GloVe (Pennington 2014) | 结合全局词汇共现统计与局部上下文窗口的优点 |
| fastText (Facebook) | 引入字符级n-gram，改善低频词和词库外单词表示 |

**范式变革：** Word2Vec带来了一种全新的NLP模型训练方式——在基础语料库上预训练词向量，再迁移到下游任务，迁移学习思想从萌芽走向成熟。

## 第三阶段：预训练语言模型时代（2018~）

**特征：** [[transformer-jia-gou|Transformer]]架构成为基石，[[yu-xun-lian-yu-yan-mo-xing|预训练语言模型]]大行其道，迁移学习思想发挥到极致。

| 模型 | 架构 | 方向 | 预训练任务 | 特点 |
|------|------|------|-----------|------|
| ELMo | 双向LSTM | 双向(伪) | 双向语言模型 | 动态词向量，解决一词多义 |
| ULMFiT | AWD-LSTM | 单向 | 语言模型 | "预训练-微调"模式的开创者 |
| GPT | Transformer | 单向 | 自回归语言模型 | 首次引入Transformer |
| BERT | Transformer Encoder | 深度双向 | MLM + NSP | 集前人大成，SOTA |
| XLNet | Transformer-XL | 双向自回归 | 排列组合LM | 融合AR和AE优点，全面超越BERT |

## 演进主线

三阶段的核心驱动力是**迁移学习**思想的逐步深化：
- 第一阶段：无迁移，每个任务独立训练
- 第二阶段：静态词向量迁移，上下文无关
- 第三阶段：动态上下文相关表征迁移，从"基于特征"到"基于微调"

## 对量化投资的启示

华泰金工认为理解NLP模型特性是将技术迁移到金融领域的前提：
- 金融文本数据已不再"另类"，Alpha竞争日益激烈
- 不同模型适用于不同任务（自回归适合生成，自编码适合理解）
- 需要选择与量化交易需求逻辑更契合的模型进行迁移应用