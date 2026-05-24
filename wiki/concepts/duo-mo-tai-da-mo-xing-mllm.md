---
type: concept
title: 多模态大模型（MLLM）
created: 2025-06-04
updated: 2025-06-04
tags: [AI, 多模态, 大模型, 计算机视觉]
related: [duo-mo-tai-si-wei-lian-mcot, gong-ju-diao-yong, gpt-kline]
sources: ["[202506040846]华泰金工GPTKlineMCoT与技术分析.md"]
---
# 多模态大模型（MLLM）

## 定义

多模态大模型（Multimodal Large Language Models, MLLMs）致力于将大模型的智能从文本的单模态泛化至图片、音频等领域，成为多模态智能的"通才"。多模态协同被认为是通往通用人工智能（AGI）的必经之路。

## 核心架构

典型的多模态大模型架构包含三个模块：

1. **编码器（Encoder）**：负责将图片、音频等多模态信息转化为隐状态。视觉编码器多基于ViT（Google，2020）或CLIP（OpenAI，2021）架构
2. **连接器（Connector）**：将编码器输出的隐状态转化为LLM可以理解的视觉Token
3. **LLM**：接收视觉Token与文本信息，生成文本输出。如需生成多模态输出，通常在LLM后额外接入生成器

## 技术演进

### 计算机视觉基础

- **CNN时代**：AlexNet（2012）、VGG（2015）、ResNet（2016）等卷积神经网络
- **Transformer时代**：ViT（2020）将CV基础架构拓展至Transformer；CLIP（2021）揭示了预训练基座模型的潜力

### 多模态大模型发展

从GPT-4o、Gemini等代表性模型开始，多模态大模型快速发展。2025年OpenAI O3的上线标志着多模态推理能力的重要突破。

## 在量化投研中的应用

[[hua-tai-jin-gong|华泰金工]]将MLLM应用于[[k-xian-ji-shu-fen-xi-ai-hua|K线技术分析]]场景，构建了[[gpt-kline|GPT-Kline]]平台。这是MLLM在金融领域具体应用场景的早期探索案例。