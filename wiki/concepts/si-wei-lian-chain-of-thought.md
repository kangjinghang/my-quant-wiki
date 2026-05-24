---
type: concept
title: 思维链（Chain-of-Thought）
created: 2025-05-14
updated: 2025-05-14
tags: [大模型, 推理, 提示词技术]
related: [ti-shi-ci-gong-cheng-prompt-engineering, shang-xia-wen-xue-xi-in-context-learning]
sources: ["[202505140721]华泰固收债市研究智能体Prompt与多Agent协同固收量化系列报告.md"]
---
# 思维链（Chain-of-Thought）

## 定义

思维链（Chain-of-Thought, CoT）是一种改进的提示技术，旨在提升大模型在复杂推理任务上的表现。它要求模型在输出最终答案之前，先展示一系列有逻辑关系的思考步骤或想法，这些步骤相互连接形成完整的思考过程，即"推理"。

## 两种形式

1. **Zero-Shot CoT**：适用于数学等问题，本质上增加了"请分步推理"的引导词
2. **Few-Shot CoT**：通过连环问题引导大模型自己设计解决方案

## 在提示词工程中的角色

思维链是[[ti-shi-ci-gong-cheng-prompt-engineering|提示词工程]]的核心理论支撑之一。好的Prompt能够从底层启发大模型的"思维链"，激活大模型的隐藏性能、优化输出。基础的思维链技术已被大模型工程师封装在模型底层，用户无需额外启发即可受益。

## 与上下文学习的关系

思维链是[[shang-xia-wen-xue-xi-in-context-learning|上下文学习]]能力的底层机制。上下文学习让模型通过上下文信息理解任务，而思维链提供了模型在理解和推理过程中的逐步展开能力。