---
type: entity
title: Qwen2-7B
created: 2025-07-18
updated: 2025-07-18
tags: [大语言模型, 阿里云, 中文NLP]
related: [glm-4-9b, intern-lm2-7b, llm-news-yu-qing-yin-zi, llm-router-gru]
sources: ["[202507180829]华泰金工LLMRouterGRU舆情分诊台赋能AI量价因子.md"]
---
# Qwen2-7B

阿里云通义千问团队发布的70亿参数大语言模型，属于Qwen2系列。发布于2024年6月底之前。

## 在本研究中的应用

作为[[llm-router-gru|LLMRouter-GRU]]研究中构建[[llm-news-yu-qing-yin-zi|LLM-News舆情因子]]的三组大模型基座之一。在中文财经文本理解方面表现良好，用于对A股新闻舆情进行情绪二分类（乐观/悲观）标注。

三模型取平均的设计有效降低了单一模型推理偏差对因子构建的影响。
