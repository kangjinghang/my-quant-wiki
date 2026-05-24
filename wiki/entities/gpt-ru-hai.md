---
type: entity
title: GPT如海
created: 2024-05-08
updated: 2024-05-08
tags: [AI系统, 代码复现, RAG, 多模态, 量化研究]
related: [jian-suo-zeng-qiang-sheng-cheng, duo-mo-tai-da-yu-yan-mo-xing, hua-tai-jin-gong, dai-ma-fu-xian, embedchain]
sources: ["[202405081528]华泰金工GPT如海RAG与代码复现.md"]
---
# GPT如海

## 概述

"[[hua-tai-jin-gong|华泰金工]]"开发的基于[[duo-mo-tai-da-yu-yan-mo-xing|多模态大语言模型]]和[[jian-suo-zeng-qiang-sheng-cheng|RAG技术]]的量化研究代码复现系统，名称取自《随园诗话》"善学者，其如海乎"。该系统能从图片或PDF文档中提取因子/AI策略信息并自动生成Python代码。

## 技术架构

### 核心组件
- **多模态模型**：GPT-4-Vision负责图像理解，GPT-4（gpt-4-0125-preview）负责代码生成
- **RAG框架**：基于[[embedchain|Embedchain]]开源框架搭建
- **嵌入模型**：OpenAI的text-embedding-3-large用于向量化
- **部署工具**：Streamlit本地HTTP端口部署（默认8501端口）

### 四步流程
1. **索引（Indexing）**：将PDF/图片等多模态数据统一转换为文本，分割为等大小块，向量化后存入向量数据库
2. **检索（Retrieval）**：将复现步骤细化为具体查询语句，检索相似度最高的K个文本块
3. **生成（Generation）**：三阶段生成——信息总结→[[zi-wo-fan-si-ji-zhi|自我反思]]→代码生成
4. **部署（Deployment）**：Streamlit WebUI本地部署

## 两套代码模板

1. **因子代码复现模板**：提取因子表达式和构建步骤，生成因子计算.py文件
2. **AI量化策略代码复现模板**：按"数据集构建→模型架构→模型训练"流程生成3个.py文件

## 测试案例

### 因子复现
- 单因子手机拍照输入：含噪音图片中表达式被准确提取
- 多因子PDF输入：38页北向因子报告中3个因子信息被有效检索并分别生成代码

### AI策略复现
- 《自适应网络》（25页）：成功生成数据集、模型架构、模型训练3个.py文件
- 《全频段量价特征选股模型》（27页）：成功生成数据集和神经网络相关代码

## 局限性

1. 系统效果不稳定，有时无法提取因子信息或提取有误
2. 生成代码存在错误（如损失函数类型混淆）
3. 提示工程仍有提升空间
4. WebUI设计较为简单