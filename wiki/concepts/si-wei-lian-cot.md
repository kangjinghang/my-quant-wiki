---
type: concept
title: 思维链（CoT）
created: 2025-06-04
updated: 2025-06-04
tags: [AI, 推理, 大模型, 提示工程]
related: [duo-mo-tai-si-wei-lian-mcot, ce-shi-jie-duan-kuo-zhan-tts, duo-mo-tai-da-mo-xing-mllm]
sources: ["[202506040846]华泰金工GPTKlineMCoT与技术分析.md"]
---
# 思维链（CoT）

## 定义

思维链（Chain of Thought, CoT）是由Google团队Wei等（2022）提出的提示工程技术，其核心思想是通过提示引导模型"一步步思考"，从而显著提升大语言模型在复杂任务上的表现。

## 技术内涵

CoT不仅是一种提示词技巧，更重要的是与各种测试阶段扩展（TTS）方法结合，让"思考"成为大模型的内生能力。通过训练过程中为模型缜密思考、结果正确、格式一致的输出赋予高奖励，引导模型在推理阶段学会生成更长的CoT，自然增加测试时计算量，提升推理表现。

## 与相关概念的关系

- **从CoT到[[duo-mo-tai-si-wei-lian-mcot|MCoT]]**：将思维链推理能力扩展到多模态领域，使大模型能基于图像进行推理
- **[[ce-shi-jie-duan-kuo-zhan-tts|测试阶段扩展（TTS）]]**：为CoT提供计算资源保障，代表模型为DeepSeek-R1

## 代表性应用

- DeepSeek-R1：从预训练基座模型开始，使用大规模强化学习训练CoT推理能力
- OpenAI O1/O3：开辟了通过CoT和TTS提升推理能力的技术路线