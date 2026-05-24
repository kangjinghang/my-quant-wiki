---
type: entity
title: Milvus向量数据库
created: 2024-04-29
updated: 2024-04-29
tags: [向量数据库, 开源, AI基础设施, 相似性搜索]
related: [xiang-liang-qian-ru-yu-yu-yi-jian-suo, rag-jian-suo-zeng-qiang-sheng-cheng]
sources: ["[202404291611]中信建投金工及基金研究逐鹿Alpha专题报告二十基于数亿新闻上下文的本地.md"]
---
# Milvus向量数据库

开源向量数据库，专为海量特征向量的相似性搜索而设计。基于异构众核计算框架，在有限计算资源下实现高效能和低成本搜索，支持十亿级别向量搜索仅需毫秒级响应。

## 在本研究中的应用
- 存储94万个1792维文本向量（来自acge_text_embedding模型嵌入）
- 建立索引以支持高效向量检索
- 通过内积计算量化文本向量间相似性，实现语义级新闻检索
- 示例：以2024年3月29日贵州茅台新闻检索相关报道

## 技术特点
- 基于[[jin-si-zui-jin-lin-sou-suo-ann|近似最近邻搜索（ANN）]]技术
- 支持哈希和基于图的搜索方法
- 高度可扩展，支持高维数据
- 与Chroma、Pinecone、Weaviate、Faiss、Qdrant等同属向量数据库产品