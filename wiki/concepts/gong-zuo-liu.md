---
type: concept
title: 工作流（Workflow）
created: 2025-02-28
updated: 2025-02-28
tags: [Agent, 自动化, 工作流, AI应用]
related: [agent-zhi-neng-ti-kuang-jia, kouzi-pingtai, dify-pingtai]
sources: ["[202502280758]华泰金工Deepseek投研大模型应用集锦.md"]
---
# 工作流（Workflow）

## 定义

工作流是[[agent-zhi-neng-ti-kuang-jia|Agent智能体框架]]中按预设步骤串联大模型调用与工具使用的自动化流程。工作流是Agent的核心执行组件，将复杂任务分解为有序的子步骤，每一步可调用不同的大模型或外部工具。

## 典型结构

一个工作流通常包含以下类型的节点：

- **大模型节点**：调用特定大模型进行文本理解、推理或生成
- **工具节点**：调用搜索插件、数据库查询等外部工具
- **判断节点**：根据前一步输出决定后续流程分支
- **输入/输出节点**：接收用户输入、格式化最终输出

## 在投研中的应用案例

### DeepSeek犀照的hot_concept_stock_search工作流

这是[[huatai-jin-gong|华泰金工]]在[[kouzi-pingtai|扣子平台]]上构建的概念股捕捉工作流：

1. **关键词提取**：由DeepSeek-V3从用户需求中提取概念关键词并扩充
2. **新闻搜索**：利用搜索插件（bingWebSearch）检索相关新闻
3. **主体及关联理由提取**：由DeepSeek-R1深度推理，提取新闻中的公司主体及概念关联理由
4. **上市公司鉴别**：在知识库中检索所有上市公司名称，由DeepSeek-V3逐一判断
5. **格式化输出**：构建包含公司名称、概念关联理由、是否上市三项信息的表格输出

### DeepSeek-Researcher的自动化报告生成工作流

在[[dify-pingtai|Dify平台]]上基于GPT-Researcher模板改造：

1. 接受研究主题输入
2. 提取与扩充关键词
3. 调用检索工具（TavilySearch）进行互联网资料检索
4. 将检索结果传递给大模型
5. 基于模板生成完整研究报告