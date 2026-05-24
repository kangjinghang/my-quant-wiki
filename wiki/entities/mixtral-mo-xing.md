---
type: entity
title: Mixtral-8x7B模型
created: 2024-04-29
updated: 2024-04-29
tags: [大语言模型, MoE, 开源, Mistral AI]
related: [moe-hun-he-zhuan-jia-jia-gou, ollama, llm-hang-ye-lun-dong-ce-lue]
sources: ["[202404291611]中信建投金工及基金研究逐鹿Alpha专题报告二十基于数亿新闻上下文的本地.md"]
---
# Mixtral-8x7B模型

由Mistral AI公司开发的先进大型语言模型，基于[[moe-hun-he-zhuan-jia-jia-gou|MoE（混合专家）]]架构。以Mistral 7B为基础，通过引入MoE结构将大型网络分解为8个专家子网络，通过门控机制选择性激活，提高效率和准确度。

## 在本研究中的角色
- **行业轮动策略**的核心推理引擎：预测未来一周表现最好的五个行业，周频调仓
- **择时策略**的对比模型之一：预测上证综指涨跌方向
- 通过[[ollama|ollama框架]]本地化部署

## 模型对比
在择时任务中，测试了四个模型：qwen:14b、Mixtral 8x7B、GPT-3.5-Turbo、GPT-4-Turbo-Preview。GPT-4-Turbo表现最优，但行业轮动策略主要使用Mixtral。报告未解释模型选择差异的原因，也未展示Mixtral与GPT-4在行业轮动任务上的直接对比。