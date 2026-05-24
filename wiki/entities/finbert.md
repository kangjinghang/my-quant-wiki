---
type: entity
title: FinBERT（金融领域预训练BERT模型）
created: 2025-06-12
updated: 2025-06-12
tags: [BERT, 金融NLP, 预训练模型]
related: [llm-fadt-ce-lue, bert-fadt-ce-lue, xgboost]
sources: ["[202506120730]华泰金工LLMFADT大模型增强文本选股.md"]
---
# FinBERT

金融领域预训练BERT模型，在[[llm-fadt-ce-lue|LLM-FADT策略]]和[[bert-fadt-ce-lue|BERT-FADT策略]]中作为文本语义编码器使用。

## 在FADT策略中的角色

FinBERT在FADT策略框架中承担文本语义编码的核心功能：

1. **微调**：使用带标注的新闻舆情数据对FinBERT进行微调，使其在测试集上获得较高的预测准确率
2. **语义编码**：对研报文本（包括原始文本和LLM重构文本）进行编码，提取CLS层768维向量作为文本语义表达
3. **特征提取**：将768维特征向量作为[[xgboost|XGBoost]]模型的输入特征

## 与大语言模型的关系

FinBERT属于Encoder-only架构（仅使用Transformer的Encoder部分），专注于文本理解与特征提取。在LLM-FADT框架中，FinBERT与大语言模型（[[qwen3-8b|Qwen3-8b]]，Decoder-only架构）形成互补：LLM负责文本生成/重构，FinBERT负责语义编码，二者分工协作。