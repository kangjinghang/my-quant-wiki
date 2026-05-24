---
type: concept
title: "Few-shot / One-shot / Zero-shot学习"
created: 2023-04-28
updated: 2023-04-28
tags: [大语言模型, 机器学习, GPT, Prompt工程]
related: [gpt-prompt-gong-cheng, gpt-zai-tou-yan-zhong-de-ying-yong, openai]
sources: ["[202304280802]华泰金工面向投资研究行业的GPT使用指南.md"]
---
# Few-shot / One-shot / Zero-shot学习

GPT等大语言模型在少量或无示例情况下理解指令并执行任务的能力，是从GPT-3论文《Language Models are Few-Shot Learners》中确立的核心概念。

## 定义

- **Zero-shot学习**：不提供任何示例，仅通过指令描述要求模型执行任务
- **One-shot学习**：提供一个示例（输入-输出对），模型基于该示例理解任务模式
- **Few-shot学习**：提供少量示例（通常2-5个），模型基于多个示例更好地理解任务要求

## 在投研中的验证

[[hua-tai-jin-gong|华泰金工]]在行情复盘案例中直接验证了这一能力梯度：

- **Zero-shot**：直接提供行情数据要求写复盘 → 生成质量不佳，形式尚可但内容分析不足，且出现[[gpt-huan-jue|杜撰内容]]
- **One-shot**：提供1组历史行情数据及对应人工复盘作为样例 → 生成质量显著提升
- **Few-shot**：提供多组样例 → 效果最优

## 理论来源

OpenAI在GPT-3论文中系统证实了大语言模型的Few-shot学习能力，模型参数规模越大，Few-shot学习效果越好。这一发现降低了对模型微调的依赖，使得通过Prompt设计即可适配多种下游任务。

## 实践启示

对于投研中的"半监督式任务"（有往期参考答案但没有当期标准答案），提供少量高质量样例是提升GPT生成质量的关键策略。