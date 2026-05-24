---
type: entity
title: Milvus
created: 2024-06-13
updated: 2024-06-13
tags: [向量数据库, 开源工具, 嵌入检索]
related: [rag-jian-suo-zeng-qiang-sheng-cheng, ju-yuan, da-yu-yan-mo-xing-ge-fen-xi-kuang-jia]
sources: ["[202406130936]逐鹿Alpha专题报告二十一基于新闻研报财务技术指标的大模型个股分析框架.md"]
---
# Milvus

高性能开源向量数据库，用于存储和检索新闻文本的Embedding向量，是[[rag-jian-suo-zeng-qiang-sheng-cheng|RAG]]架构的核心基础设施。

## 在个股分析框架中的应用

在[[zhong-xin-jian-tou-jin-gong-ji-ji-yan-jiu-tuan-dui|中信建投金工团队]]的LLM个股分析框架中，Milvus承担以下角色：

1. **向量存储**：将经SimHash去重、切分和Embedding向量化后的新闻文本存入Milvus
2. **语义检索**：查询时通过时间戳和向量距离，检索最近一周与个股最相关的3条新闻
3. **性能优势**：极大提升信息检索的速度与精准度

## 数据处理流程

来自[[ju-yuan|聚源]]的50万+财经新闻 → SimHash去重/特殊字符剔除 → 文本切分 → Embedding向量化 → 存入Milvus → 语义检索匹配