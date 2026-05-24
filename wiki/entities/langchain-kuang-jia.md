---
type: entity
title: LangChain框架
created: 2024-04-29
updated: 2024-04-29
tags: [开发框架, RAG, LLM, 开源]
related: [rag-jian-suo-zeng-qiang-sheng-cheng, milvus-xiang-liang-shu-ju-ku, ollama]
sources: ["[202404291611]中信建投金工及基金研究逐鹿Alpha专题报告二十基于数亿新闻上下文的本地.md"]
---
# LangChain框架

RAG（检索增强生成）领域的核心技术框架之一，与LlamaIndex并列，为大型语言模型应用开发提供支持。装备了一系列高级组件和工具，增强开发者构建复杂应用的能力。

## 在本研究中的应用
- **数据加载**：提供WEB、PDF、JSON、CSV等多种格式数据加载工具
- **文本切分**：使用RecursiveCharacterTextSplitter，按"\n\n"→"\n"→" "→""逐级切分，500字符/段
- **LLM接口**：统一管理本地模型和商业模型（GPT、Moonshot等），支持便捷API调用
- **RAG链路**：将检索结果与用户查询整合为提示词（prompt），引导LLM生成回答

## 核心组件
- TextSplitter系列：文本分割工具
- LLMs接口：模型管理与调用
- Retriever：向量数据库检索接口
- Chain：将检索与生成串联的工作流