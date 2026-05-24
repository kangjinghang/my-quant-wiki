---
type: concept
title: 多模态大语言模型（MLLM）
created: 2024-05-08
updated: 2024-05-08
tags: [AI技术, 多模态, 大语言模型, 计算机视觉]
related: [jian-suo-zeng-qiang-sheng-cheng, gpt-ru-hai, openai]
sources: ["[202405081528]华泰金工GPT如海RAG与代码复现.md"]
---
# 多模态大语言模型（MLLM）

## 概述

多模态大语言模型（Multimodal Large Language Model, MLLM）是能够同时感知和生成文本、图像、音频等多种模态内容的AI模型。相比传统仅能处理单一模态（如文本）的大语言模型，MLLM拥有更全面的环境感知和交互能力，更接近通用人工智能（AGI）的愿景。

## 发展历程

- **2021年**：OpenAI提出CLIP模型，实现文本与图像数据之间的映射，成为MLLM基石
- **2022年**：DeepMind推出Flamingo模型，将预训练视觉模型和语言模型相连接
- **2023年10月**：OpenAI推出GPT-4-Vision，展现强大的多模态感知和多任务能力
- **当前**：MLLM已具备同时感知文本、图像、音频的能力，并逐渐发展出生成多模态内容的能力

## 核心能力

1. **图像理解**：从图表中提取数据，回答图片相关问题
2. **跨模态映射**：在不同模态间建立语义关联
3. **多模态生成**：生成包含文本、图像等多种形式的输出

## 在量化研究中的价值

量化研究报告蕴含丰富的多模态数据（文本和图表），传统LLM只能处理文本而无法提取以图表形式呈现的信息。MLLM的图像感知能力可以：
- 从研究报告图表中提取因子表达式和参数
- 理解表格图片中的数据关系
- 将多模态信息统一转换为文本描述供后续处理

## 在"GPT如海"中的应用

[[gpt-ru-hai|GPT如海]]使用GPT-4-Vision作为多模态引擎，将PDF中的图片和用户上传的照片转换为文本描述，解决传统LLM无法处理研究报告图表的局限。

## 参考文献

- Yang et al. (2023). The dawn of LMMs: Preliminary explorations with GPT-4V. arXiv:2309.17421
- Zhang et al. (2024). MM-LLMs: Recent advances in multimodal large language models. arXiv:2401.13601