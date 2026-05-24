---
type: entity
title: 聚源（Gildata）
created: 2024-06-13
updated: 2024-06-13
tags: [数据供应商, 金融数据, 新闻数据]
related: [wan-de, dong-fang-cai-fu, da-yu-yan-mo-xing-ge-fen-xi-kuang-jia]
sources: ["[202406130936]逐鹿Alpha专题报告二十一基于新闻研报财务技术指标的大模型个股分析框架.md"]
---
# 聚源（Gildata）

中国金融数据供应商，提供财经新闻数据库服务。

## 数据特征

在[[da-yu-yan-mo-xing-ge-fen-xi-kuang-jia|LLM个股分析框架]]中，聚源提供新闻数据：

- **规模**：汇聚主流财经网站资源，超过500,000条精选财经新闻文章
- **内容覆盖**：市场动态、宏观经济指标、公司业绩等
- **更新频率**：平均每日约1,061篇
- **文本长度**：中位数519字，平均826字

## 与其他数据源的对比

| 数据源 | 提供数据 | 在LLM框架中的角色 |
|--------|---------|------------------|
| [[wan-de|万得]] | 技术指标、财务数据 | 结构化数据输入 |
| **聚源** | 新闻数据 | 经[[rag-jian-suo-zeng-qiang-sheng-cheng|RAG]]处理后输入 |
| [[dong-fang-cai-fu|东方财富]] | 研报摘要 | 消融实验中贡献最大的数据源 |