---
type: concept
title: Agent代理（LLM角色设定）
created: 2024-04-29
updated: 2024-04-29
tags: [Agent, LLM, 角色设定, 结构化输出]
related: [llm-ze-shi-ce-lue, llm-hang-ye-lun-dong-ce-lue]
sources: ["[202404291611]中信建投金工及基金研究逐鹿Alpha专题报告二十基于数亿新闻上下文的本地.md"]
---
# Agent代理（LLM角色设定）

模拟资深分析师的LLM角色设定，专门分析新闻数据和市场状态并按既定格式输出预测结果。是LLM量化策略实现的关键机制。

## 核心设计
- **角色定义**：模拟资深金融分析师
- **输入信息**：过去一周市场关键新闻 + 历史表现数据
- **输出格式**：按既定格式输出预测结果（涨/跌方向或行业推荐列表）
- **确定性控制**：temperature = 0，top_k = 1，确保每次预测唯一性

## 关键挑战
- 部分模型（Gemma、Llama2）未能按要求输出有效结构化结果
- temperature=0仅降低但未完全消除不确定性
- 模型初始化随机数种子会对结果产生影响
- 提示词工程（Prompt Engineering）质量直接影响输出可靠性