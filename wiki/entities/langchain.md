---
type: entity
title: LangChain
created: 2024-02-22
updated: 2026-05-23
tags: [开源框架, 大语言模型, Python, 应用开发, 开发框架, LLM工具, 多轮对话, AI框架, 开源, RAG, Agent, 工具, Agent框架, 大模型]
related: [da-yu-yan-mo-xing, gpt-yin-zi-gong-chang, duo-zhi-neng-ti-xi-tong, python-bian-cheng-yu-yan, tong-yi-qian-wen, deepseek, si-wei-lian-yu-zu-he-ce-lue, jian-suo-zeng-qiang-sheng-cheng, graphrag, duo-agent-xie-tong-xi-tong, jian-suo-zeng-qiang-sheng-cheng-rag, lightrag, hua-tai-gu-shou, agentic-rag]
sources: ["[202402220851", "[202406130936", "[202502261306", "[202505140721"]广发金工从知识库到知识图谱DeepSeekGraphRAG.md", "[202505140721]华泰固收债市研究智能体Prompt与多Agent协同固收量化系列报告.md"]
---
# LangChain

LangChain是一个开源的[[python-bian-cheng-yu-yan|Python]]框架，旨在利用[[da-yu-yan-mo-xing|大语言模型]]开发端到端的应用程序。通过提供的模块和工具，开发者可以将大语言模型集成到应用程序中，显著降低基于大语言模型的应用开发门槛。LangChain是目前影响力最大的大语言模型应用开发框架之一，集成了包括[[jian-suo-zeng-qiang-sheng-cheng|RAG]]和Agent功能作为大语言模型的外挂工具，提升大模型在专业垂直领域的回答水平，同时为[[duo-zhi-neng-ti-xi-tong|多智能体系统]]的实现提供了重要的基础设施。

## 框架组成

LangChain覆盖了大语言模型应用从开发到产品化再到部署的全过程，分为四个部分：

1. **LangChain Libraries**：Python和JavaScript库，包含各模块的接口和集成
2. **LangChain Templates**：大量任务的提示模版
3. **LangServe**：将LangChain模块直接部署为REST接口
4. **LangSmith**：调试、测试、评估平台

## 核心设计理念

- **模块化设计**：可组合不同模块实现自定义功能
- **提示模版（Prompt Template）**：将动态信息转换为适合大语言模型的格式，指定Agent的角色和工作内容
- **输出解析器**：将大语言模型输出转换为格式化信息
- **智能体与工具组**：根据用户输入决定调用合适的工具

## 核心组件

### RAG模块

LangChain的RAG模块支持从外部数据库检索相关信息作为大模型回答参考，具体流程如下：

1. **检索（Retrieve）**：将用户问题送到知识库中检索相关内容
2. **增强（Augment）**：将问题和检索内容构成prompt
3. **生成（Generate）**：将prompt送入LLM生成回答

### Agent模块

Agent模块是自主感知环境、做出决策并执行行动的智能体系统，拥有记忆和行为自主性。基于LangChain的Agent可以被配置成在需要时调用检索工具，从向量数据库中获取额外信息，再决定下一步行动。这种自主检索能力让Agent在面对复杂任务时能够一边对话或规划，一边查询资料佐证自己的判断。

### Memory组件

LangChain的**Memory组件**用于管理多轮对话记忆，在[[si-wei-lian-yu-zu-he-ce-lue|思维链（CoT）策略]]中发挥关键作用：

- **功能**：将历史对话内容与当前提示词结合，形成新的输入提示词
- **目的**：使大模型能参照之前的分析内容回应当前问题，实现逐步推理
- **局限性**：随记忆内容积累，token数量显著增长，导致成本上升和输出质量下降

## 在量化研究中的应用

### GPT因子工厂

[[gpt-yin-zi-gong-chang|GPT因子工厂]]的设计参考了LangChain的模块化思路，包括提示模版、输出解析器和智能体与工具组的设计理念。

### 个股分析框架

在基于新闻、研报、财务和技术指标的大模型个股分析框架中，LangChain被用于管理多轮对话记忆。由于Memory组件导致token膨胀问题，CoT策略最终未被采用，改为Bucket策略（所有信息一次性结构化输入）。

## 在固收研究中的角色

在[[hua-tai-gu-shou|华泰固收]]2025年报告中，LangChain作为Agent框架被提及，用于构建[[agentic-rag|Agentic RAG]]系统，使Agent能够自主检索并调用外部知识佐证判断。

LangChain也是[[lightrag|lightRAG]]等轻量化RAG框架支持对接的主要Agent框架之一，可作为多Agent系统的底层编排工具。