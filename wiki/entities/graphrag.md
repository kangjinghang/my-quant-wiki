---
type: entity
title: GraphRAG
created: 2025-02-26
updated: 2025-02-26
tags: [AI框架, 知识图谱, 微软, 检索增强生成, 自然语言处理]
related: [jian-suo-zeng-qiang-sheng-cheng, zhi-shi-tu-pu, she-qu-jian-ce-yu-leiden-suan-fa, deepseek-r1]
sources: ["[202502261306]广发金工从知识库到知识图谱DeepSeekGraphRAG.md"]
---
# GraphRAG

由微软开源的图增强检索生成框架，通过构建基于实体的[[zhi-shi-tu-pu|知识图谱]]和社区摘要来扩展传统[[jian-suo-zeng-qiang-sheng-cheng|RAG]]系统的能力，使其能够处理更广泛的用户问题和更大量的源文本。

## 核心流程

1. **文本单元切分**：将输入文本切割为可分析的Text Units
2. **实体和关系提取**：使用大模型从Text Units中提取实体、关系和关键声明
3. **实体消解**：利用LLM将代表同一实体但名称不同的节点合并
4. **图构建**：使用[[she-qu-jian-ce-yu-leiden-suan-fa|Leiden算法]]进行层次聚类
5. **社区总结**：从下到上生成每个社区及其成员的总结

## 检索方式

- **全局搜索（Global Search）**：利用社区总结回答关于整体语料库的概况性问题
- **局部搜索（Local Search）**：针对特定实体，向其邻居扩展搜索获取精准答案
- **DRIFT搜索**：局部搜索的增强版，引入社区信息上下文提供更深入推理

## 相比传统RAG的优势

1. **增强知识表示**：捕捉概念和实体之间的复杂关系
2. **可解释和可验证**：图结构可视化便于检查调试
3. **复杂推理**：LLM集成使GraphRAG更好理解用户查询
4. **Token成本降低**：通过动态社区选择，Token成本减少77%
5. **增量索引**：支持在不重建整个索引的情况下快速整合新数据

## 本土化注意事项

微软原生GraphRAG的提示词和输出多为英文，处理中文金融研报需要额外修改提示词工程以确保结果实用性。settings.yaml中的api_key、api_base、type和model参数需根据实际使用的模型进行调整。

## 相关系统

蚂蚁集团基于GraphRAG框架构建了DB-GPT系统，通过LLM服务实现文档三元组提取，写入图数据库，并支持子图召回和上下文生成。