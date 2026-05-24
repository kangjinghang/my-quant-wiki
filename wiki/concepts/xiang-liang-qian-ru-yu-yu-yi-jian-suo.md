---
type: concept
title: 向量嵌入与语义检索
created: 2024-04-29
updated: 2024-04-29
tags: [向量嵌入, 语义检索, embedding, 向量数据库, NLP]
related: [rag-jian-suo-zeng-qiang-sheng-cheng, milvus-xiang-liang-shu-ju-ku]
sources: ["[202404291611]中信建投金工及基金研究逐鹿Alpha专题报告二十基于数亿新闻上下文的本地.md"]
---
# 向量嵌入与语义检索

将文本通过嵌入模型映射为高维数值向量，存储于向量数据库中，以支持基于语义相似性的高效检索。区别于传统字符串精确匹配，向量空间模型通过计算向量间相似度实现语义级检索，有效降低计算复杂度并捕捉深层语义信息。

## 文本嵌入（Embedding）
将文本映射为固定维度的数值向量，支持语义相似度、文本聚类、文本分类、信息检索、问答系统等NLP任务。

### 常用中文嵌入模型
- OpenAI text-embedding-ada-002
- MOKA m3e
- 阿里 gte
- 智源 bge
- **acge_text_embedding**（本研究采用）：合合信息技术团队开发，1792维输出，中文表现最优

## 近似最近邻搜索（ANN）
向量数据库使用的核心搜索技术，包括哈希和基于图的方法，实现十亿级向量毫秒级检索。以[[jin-si-zui-jin-lin-sou-suo-ann|近似最近邻搜索]]为基础。

## 在本研究中的实现
1. 94万子文本 → acge模型嵌入 → 94万个1792维向量
2. 向量存入[[milvus-xiang-liang-shu-ju-ku|Milvus]]并建立索引
3. 通过内积计算量化向量间相似性
4. 示例：输入"贵州茅台"新闻查询，语义检索相关报道