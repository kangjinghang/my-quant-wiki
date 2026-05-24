---
type: entity
title: OpenAI
created: 2023-04-28
updated: 2026-05-23
tags: ["组织", "人工智能", "NLP", "大语言模型", "研究机构", "人工智能公司", "GPT", "公司", "AI公司", "AI", "OpenAI"]
related: ["transformer-jia-gou", "yu-xun-lian-yu-yan-mo-xing", "bert-mo-xing", "gpt-xi-lie-mo-xing", "rlhf", "chatgpt", "kuo-san-mo-xing", "gpt-prompt-gong-cheng", "gpt-zai-tou-yan-zhong-de-ying-yong", "few-shot-xue-xi", "chatgpt-gpt-xi-lie", "da-yu-yan-mo-xing", "da-yu-yan-mo-xing-llm", "duo-mo-tai-da-mo-xing", "duo-mo-tai-da-yu-yan-mo-xing", "jian-suo-zeng-qiang-sheng-cheng", "gpt-ru-hai", "o1-preview", "gpt-yin-zi-gong-chang"]
sources: ["[202212181100", "[202303261005", "[202304280802", "[202311161714", "[202405081528", "[202503252259"]", "[202503252259]"]
---

# OpenAI

美国人工智能研究公司，是全球领先的人工智能研究机构与公司，大语言模型领域的领军企业。创建了[[chatgpt-gpt-xi-lie|GPT系列模型]]、Codex、InstructGPT、ChatGPT及[[o1-preview]]等产品，也是[[gpt-ru-hai|GPT如海]]系统的核心模型提供方。

## 基本信息

- **总部**：美国旧金山
- **核心产品**：GPT系列[[da-yu-yan-mo-xing-llm|大语言模型]]（GPT-3、GPT-3.5、GPT-4等）、ChatGPT、o1系列

## 核心产品

- **GPT系列**：从GPT-1到GPT-4的大语言模型演进路线，采用[[transformer-jia-gou|Transformer]]架构和自注意力机制。
- **ChatGPT**：基于GPT模型的对话式AI产品，具备文本生成、总结、提取、分类、改写等七大核心能力。ChatGPT的推出引发大语言模型应用的革命性进展。
- **GPT-4V**：[[duo-mo-tai-da-mo-xing|多模态大模型]]，可接受"图片-文字"混合输入，展现强大的图像理解能力。2023年10月正式推出，展现强大的多模态感知能力。
- **o1-preview**：大语言模型，具备强推理能力。在[[hua-tai-jin-gong|华泰金工]]的[[gpt-yin-zi-gong-chang|GPT因子工厂]]研究中被用于自动生成300个高频量价选股因子。
- **GPTs**：2023年11月发布的定制化ChatGPT平台，允许用户通过自然语言描述创建专属AI应用，无需编程知识。
- **Codex**：基于代码训练的模型，注入逻辑推理和编程能力。
- **InstructGPT**：通过指令微调+[[rlhf|RLHF]]训练的模型。
- **text-embedding-3-large**：文本嵌入模型，用于[[jian-suo-zeng-qiang-sheng-cheng|RAG]]架构中的向量化索引和检索。

## 关键里程碑

- **2018年**：发布GPT-1，基于Transformer解码器的生成式预训练模型
- **2019年**：发布GPT-2（15亿参数），探索zero-shot能力，放弃下游任务微调
- **2020年**：发布GPT-3（1750亿参数），展现[[zhi-neng-yong-xian|智能涌现]]能力，提出[[ti-shi-xue-xi|提示学习]]和上下文学习
- **2021年**：发布Codex（代码训练）；提出CLIP模型，实现文本与图像数据的映射，成为多模态大模型基石
- **2022年**：发布InstructGPT（指令微调+RLHF），演进至GPT-3.5；**11月**发布ChatGPT，基于GPT-3.5经RLHF训练，全球爆火
- **2023年**：发布GPT-4，参数规模达万亿以上，发展为多模态大模型；**10月**推出GPT-4-Vision多模态版本；**11月**推出GPTs定制化平台
- **2024年**：发布o1-preview推理模型，展现强推理与代码生成能力

## 核心技术路线与贡献

OpenAI坚持"规模即能力"的理念，通过持续增大模型参数规模和训练数据量来提升模型性能。在GPT-3到ChatGPT的进化中，三个关键步骤发挥了决定性作用：

1. **代码训练**：注入逻辑推理和[[si-wei-lian|思维链]]能力
2. **指令微调**：提升遵循指令的能力
3. **RLHF**：对齐人类价值观，提升安全性和对话能力

### 关键技术贡献

- Transformer架构的应用（GPT系列）
- 预训练+微调范式
- 基于人类反馈的强化学习（RLHF）
- 多模态学习（GPT-4V）
- CLIP模型（2021年）：文本与图像数据映射，多模态大模型基石
- 文本嵌入模型（text-embedding系列）：支撑RAG检索架构

## 在GPT如海系统中的角色

在[[gpt-ru-hai|GPT如海]]系统中，OpenAI作为核心模型提供方，提供以下能力：

- **GPT-4-Vision**：提供多模态图像理解能力，将图片中的图表、公式转换为文本描述
- **GPT-4（gpt-4-0125-preview）**：负责代码生成，表现出最强的代码准确性和可运行性
- **text-embedding-3-large**：文本嵌入模型，用于RAG架构中的向量化索引和检索

## 与金融量化的关联

OpenAI的大语言模型产品在量化投资领域展现了显著的应用潜力，主要体现在以下方面：

### GPT因子工厂研究

在[[hua-tai-jin-gong|华泰金工]]的[[gpt-yin-zi-gong-chang|GPT因子工厂]]研究中，利用o1-preview模型自动生成300个高频量价选股因子，分别基于：
- 分钟线数据（100个因子）
- [[deng-liang-k-xian|等量K线]]数据（100个因子）
- [[tick-shu-ju|tick数据]]（100个因子）

该研究验证了大语言模型在量化因子挖掘中的有效性。

### 数据处理与代码生成

ChatGPT在量化投资领域展现了数据处理、文本分析、代码生成等应用潜力，详见[[llm-liang-hua-tou-zi-ying-yong|LLM在量化投资中的应用]]。

## 技术特征（华泰金工报告引用版本）

OpenAI开发的ChatGPT（基于GPT-3.5）是[[hua-tai-jin-gong|华泰金工]]研究报告《面向投资研究行业的GPT使用指南》的核心研究对象。报告中所有案例均基于ChatGPT 3.5网页版实现。

- 上下文窗口：4096 tokens
- 训练数据截止：2021年9月
- 支持[[few-shot-xue-xi|Zero-shot、One-shot、Few-shot学习]]

### 关键引用

报告引用了OpenAI发表于GPT-3论文《Language Models are Few-Shot Learners》中的核心发现，证实GPT具有基于少量甚至零示例理解指令并执行任务的能力。