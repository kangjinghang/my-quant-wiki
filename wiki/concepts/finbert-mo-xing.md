---
type: concept
title: FinBERT模型
created: 2022-12-19
updated: 2022-12-19
tags: [NLP, 预训练模型, 金融NLP, BERT]
related: [bert-mo-xing, shang-jian-ke-ji, adapter-bert-wei-tiao, cls-ceng-bian-ma, wen-ben-fadt-xuan-gu]
sources: ["[202212190800]华泰金工再探文本FADT选股.md"]
---
# FinBERT模型

**FinBERT** 是由[[shang-jian-ke-ji|熵简科技]]于2020年末开源的金融领域预训练中文[[bert-mo-xing|BERT]]模型，在大规模金融语料上进行预训练，在金融领域多个下游任务中性能超过原版BERT。

## 模型概况

- **架构：** 与原版BERT相同（双向Transformer编码器）
- **训练语料：** 约30亿Tokens金融文本
  - 金融财经类新闻（约100万篇）
  - 研报与上市公司公告（约200万篇，500+机构，9000家公司）
  - 金融类百科词条（约100万条）
- **开源地址：** GitHub valuesimplex/FinBERT

## 预训练任务

### 字词级别

1. **Financial Whole Word Mask：** 随机遮住部分字词让模型预测，采用全词Mask方法（对组成同一词语的汉字全部Mask），使模型学习金融学概念之间的相关性
2. **Next Sentence Prediction（NSP）：** 预测两句话是否为上下文关系

### 任务级别

1. **研报行业分类：** 利用点评类研报自动生成行业标签语料，每个行业5k-20k条，共计约40万条
2. **财经新闻金融实体识别：** 基于工商信息库和董监高信息构建命名实体识别语料，约50万条

## 在FADT选股中的应用

FinBERT在[[wen-ben-fadt-xuan-gu|文本FADT选股]]框架中作为文本编码器使用：

1. 使用万得新闻舆情标注数据（14.8万条）进行[[adapter-bert-wei-tiao|Adapter-BERT微调]]，分类准确率达95%+
2. 微调后提取[[cls-ceng-bian-ma|CLS层768维向量]]作为研报文本的语义表征
3. 将编码向量输入XGBoost进行二次训练

## 与原版BERT的对比

FinBERT在金融领域任务上全面优于原版BERT，核心优势在于：
- 金融专业术语的语义理解更准确
- 对研报文本的结构和表达习惯更熟悉
- 在金融情感分类等任务中表现更优
