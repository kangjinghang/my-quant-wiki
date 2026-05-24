---
type: entity
title: BERT模型
created: 2023-11-16
updated: 2023-11-16
tags: [预训练模型, 自然语言处理, Google, Transformer]
related: [transformer-jia-gou, da-yu-yan-mo-xing, chatgpt-gpt-xi-lie]
sources: ["[202311161714]从RNN到ChatGPT大模型的发展与应用上.md"]
---
# BERT模型

BERT（Bidirectional Encoder Representations from Transformers）是Google于2018年提出的预训练语言模型，是自然语言处理领域的里程碑式工作。

## 核心特征

- **架构**：使用[[transformer-jia-gou|Transformer]]编码器作为特征抽取器
- **双向编码**：真正的双向编码，同时提取目标词元上下文两个方向的特征（区别于ELMo的两个单向拼接）
- **预训练任务**：完形填空式训练，根据上下文预测被遮蔽的词元

## 与GPT路线的对比

| 维度 | BERT | GPT |
|------|------|-----|
| 特征抽取器 | Transformer编码器 | Transformer解码器 |
| 编码方向 | 双向 | 单向（自回归） |
| 预训练任务 | 完形填空 | 下一个词预测 |
| 语义理解 | 同等规模下更强 | 规模扩大后涌现能力更强 |

## 历史意义

BERT在发布后短时间内击败了先发布的GPT-1模型，在多项NLP基准测试中取得了突破性表现。这一结果促使OpenAI转向"以规模取胜"的策略路线，最终催生了[[chatgpt-gpt-xi-lie|GPT-3]]及后续的大语言模型。