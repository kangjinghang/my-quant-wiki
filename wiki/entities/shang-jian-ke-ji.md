---
type: entity
title: 熵简科技
created: 2022-12-19
updated: 2022-12-19
tags: [AI公司, NLP, FinBERT, 金融科技]
related: [finbert-mo-xing, bert-mo-xing]
sources: ["[202212190800]华泰金工再探文本FADT选股.md"]
---
# 熵简科技

一家专注于金融科技与自然语言处理的科技公司，于2020年末开源了[[finbert-mo-xing|FinBERT]]模型（GitHub项目地址：valuesimplex/FinBERT）。

## FinBERT开源贡献

熵简科技开源的FinBERT是一款在大规模金融领域语料上预训练的中文BERT模型，其训练语料包括：

- **金融财经类新闻：** 约100万篇，覆盖最近十年
- **研报与上市公司公告：** 约200万篇，来自500+境内外研究机构，涉及9000家上市公司
- **金融类百科词条：** 约100万条，来自Wiki等渠道

经预处理后总计约**30亿Tokens**，超过原生中文BERT的训练规模。

## 预训练任务创新

熵简科技的FinBERT在标准BERT预训练任务基础上，增加了金融领域专属任务：

1. **字词级别：** Financial Whole Word Mask（全词遮蔽）+ Next Sentence Prediction
2. **任务级别：** 研报行业分类（约40万条语料）+ 财经新闻金融实体识别（约50万条语料）
