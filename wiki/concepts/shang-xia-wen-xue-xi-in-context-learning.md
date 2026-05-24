---
type: concept
title: 上下文学习（In-Context Learning）
created: 2025-05-14
updated: 2025-05-14
tags: [大模型, 学习范式, 提示词技术]
related: [ti-shi-ci-gong-cheng-prompt-engineering, si-wei-lian-chain-of-thought]
sources: ["[202505140721]华泰固收债市研究智能体Prompt与多Agent协同固收量化系列报告.md"]
---
# 上下文学习（In-Context Learning）

## 定义

上下文学习是大模型的一种重要能力，它允许模型通过上下文信息来理解任务并生成相应的输出，而无需修改模型参数。这是[[ti-shi-ci-gong-cheng-prompt-engineering|提示词工程]]设计方法的理论核心。

## 三种形式

1. **Zero-shot Learning（零样本学习）**：不给模型任何样例，仅通过自然语言指令指导模型完成任务。优点是灵活性极高，但模型可能无法准确把握任务的细微差别
2. **Few-shot Learning（少样本学习）**：给模型多个任务示例，模型通过示例更好地理解任务意图和答案标准，通常比Zero-shot性能更好
3. **思维链增强**：结合[[si-wei-lian-chain-of-thought|思维链]]机制，通过示例展示推理步骤

## 在固收研究中的应用

上下文学习是固收研究Prompt设计的理论基础。通过提供研究框架示例（如"债券分析的五方面"、"转债四大回报驱动力"），可以帮助大模型更好地理解研究任务的预期输出格式和分析深度，从而生成更专业的投研内容。