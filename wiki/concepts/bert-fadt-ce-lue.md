---
type: concept
title: BERT-FADT策略
created: 2025-06-12
updated: 2025-06-12
tags: [BERT, 文本选股, 分析师研报, 因子投资]
related: [llm-fadt-ce-lue, finbert, xgboost, hua-tai-jin-gong]
sources: ["[202506120730]华泰金工LLMFADT大模型增强文本选股.md"]
---
# BERT-FADT策略

BERT-FADT（BERT-based Fundamental Analysis Driven by Text）策略是[[hua-tai-jin-gong|华泰金工]]在《人工智能63：再探文本FADT选股》（20221028）中提出的文本选股策略，是[[llm-fadt-ce-lue|LLM-FADT策略]]的前身版本。

## 策略框架

1. 使用微调版[[finbert|FinBERT]]对分析师研报文本进行语义编码，提取CLS层768维特征向量
2. 将特征向量作为输入，以研报发布前后两日个股超额收益为标签，训练[[xgboost|XGBoost]]模型
3. 通过滚动训练机制构建选股因子

## 与LLM-FADT的区别

BERT-FADT仅使用**原始分析师研报文本**作为输入，而LLM-FADT在此基础上增加了大语言模型对原始文本的多角度重构（标题新解、行情催化剂、"言外之意"、潜在风险、收益指引），使XGBoost模型获得更丰富的文本信息输入。

在回测对比中，LLM增强后的LLM-FADT在多头等权组合和因子增强Top25组合上均显著优于BERT-FADT。

## 在FADT系列中的位置

- **人工智能57**（20220701）：首次提出文本FADT选股框架
- **人工智能63**（20221028）：BERT-FADT策略，引入FinBERT隐藏层编码
- **人工智能92**（20250612）：LLM-FADT策略，引入大模型文本重构增强