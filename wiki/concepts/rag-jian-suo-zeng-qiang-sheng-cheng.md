---
type: concept
title: RAG（检索增强生成）
created: 2024-04-29
updated: 2026-05-23
tags: [RAG, 信息检索, 文本生成, LLM, 知识库, 检索增强生成, 向量数据库, 语义检索, LLM应用]
related: ["xiang-liang-qian-ru-yu-yu-yi-jian-suo", "langchain-kuang-jia", "milvus-xiang-liang-shu-ju-ku", "llm-ze-shi-ce-lue", "llm-hang-ye-lun-dong-ce-lue", "milvus", "da-yu-yan-mo-xing-ge-fen-xi-kuang-jia", "ju-yuan", "xiang-liang-qian-ru-yu-yi-jian-suo"]
sources: ["[202404291611", "[202406130936"]中信建投金工及基金研究逐鹿Alpha专题报告二十基于数亿新闻上下文的本地.md", "[202406130936]逐鹿Alpha专题报告二十一基于新闻研报财务技术指标的大模型个股分析框架.md"]
---
# RAG（检索增强生成）

**Retrieval-Augmented Generation（检索增强生成）** 是一种结合信息检索与大语言模型生成的技术框架，旨在提升大型语言模型的性能和输出准确性。RAG通过从外部知识库检索相关信息，辅助LLM生成更准确、更丰富的回答，同时减少模型幻觉（hallucination）问题，用于高效处理海量非结构化文本数据。

## 核心原理

RAG的核心思路是将"检索"与"生成"两个步骤解耦，形成三阶段流水线：

1. **离线索引阶段**：对原始文本进行清洗、切分、Embedding向量化，存入向量数据库（如[[milvus|Milvus]]）
2. **在线检索阶段**：将查询请求向量化，在向量数据库中通过语义相似度检索最相关的文本片段
3. **生成阶段**：将检索到的文本片段作为上下文，输入LLM进行深度分析和生成

## 核心组件

- **信息检索（Retrieve）**：在大型知识库或文档集合中搜索与查询相关的信息
- **文本生成（Generate）**：根据检索到的信息生成连贯、准确的回答

## 技术优势

1. **提高准确性**：提高答案的准确性和相关性，通过语义匹配提升检索精准度（超越关键词匹配）
2. **增加可信度**：引用外部知识库信息，增加可信度
3. **便于知识更新**：无需重新训练模型即可更新知识
4. **领域定制化**：可引入特定领域知识，支持领域定制化
5. **突破token限制**：解决长文本输入的token限制问题
6. **降低推理成本**：仅传入相关片段而非全部数据，降低LLM推理成本

## 局限性

- **文本切分风险**：文本切分可能破坏连贯信息或合并无关内容
- **Embedding质量依赖**：Embedding质量直接影响检索效果

## 方案选择逻辑

面对亿级长度新闻文本，重新预训练或微调模型成本过高，RAG框架在效率和成本之间取得平衡，成为最优方案选择。

## 在量化投资中的应用

### 市场分析系统（中信建投金工团队）

构建了完整的本地化RAG系统用于市场分析：

- **知识库构建**：44万条财经新闻→94万子文本→94万条1792维向量→[[milvus-xiang-liang-shu-ju-ku|Milvus]]存储
- **技术栈**：[[langchain-kuang-jia|LangChain]] + [[milvus-xiang-liang-shu-ju-ku|Milvus]] + [[ollama|ollama]] + [[mixtral-mo-xing|Mixtral-8x7B]]
- **下游策略**：[[llm-ze-shi-ce-lue|LLM择时]]、[[llm-hang-ye-lun-dong-ce-lue|LLM行业轮动]]、LLM复合策略

### 个股分析框架

在[[da-yu-yan-mo-xing-ge-fen-xi-kuang-jia|LLM个股分析框架]]中，RAG用于处理来自[[ju-yuan|聚源]]的50万+财经新闻：

- **问题**：新闻数据内容和格式多样复杂，直接输入模型存在挑战
- **解决方案**：通过Embedding语义检索，精准捕捉新闻深层语义信息
- **检索策略**：按时间戳+向量距离，检索最近一周与个股最相关的3条新闻