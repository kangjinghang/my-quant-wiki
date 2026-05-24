---
type: entity
title: Dify平台
created: 2025-02-28
updated: 2025-02-28
tags: [LLMOps, 开源, AI开发平台, 本地部署]
related: [kouzi-pingtai, llmops, agent-zhi-neng-ti-kuang-jia, deepseek]
sources: ["[202502280758]华泰金工Deepseek投研大模型应用集锦.md"]
---
# Dify平台

## 基本信息

Dify是由苏州语灵人工智能科技有限公司开发的开源[[llmops|LLMOps]]平台，帮助用户快速创建可视化、可运营的AI应用。在[[huatai-jin-gong|华泰金工]]的研究中，Dify平台因支持本地部署而更适合投研机构的内部应用需求。

## 核心特性

- **开源免费**：源代码公开，支持自由定制
- **本地部署**：满足机构数据安全需求，防止敏感信息泄露
- **可视化编辑**：提供拖拽式应用构建界面
- **模板丰富**：提供多种专业大模型应用模板（如GPT-Researcher）
- **流程追踪**：支持运行流程跟踪，便于调试和优化

## 在投研中的应用

华泰金工在Dify平台上构建了**DeepSeek-Researcher**智能体，主要功能是围绕特定主题自动检索互联网资料并生成研究报告。该应用基于"GPT-Researcher EN"模板改造，接受研究主题为输入，通过关键词提取与扩充、互联网资料检索（TavilySearch）、大模型生成等步骤自动产出研究报告。

## 与扣子平台的对比

[[kouzi-pingtai|扣子平台]]强调易用性和多平台分发，适合快速原型验证；Dify平台则更注重机构级需求，支持本地部署和开源定制，适合对数据安全有较高要求的投研场景。