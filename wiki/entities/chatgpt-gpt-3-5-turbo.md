---
type: entity
title: ChatGPT（gpt-3.5-turbo）
created: 2023-08-14
updated: 2023-08-14
tags: [大语言模型, OpenAI, 情感分析, NLP]
related: [open-ai, bert-mo-xing, da-yu-yan-mo-xing-jin-rong-qing-gan-fen-xi, gpt-chao-yu-qi]
sources: ["[202308141622]华安金工ChatGPT与研报文本情绪的碰撞量化研究系列报告之十一.md"]
---
# ChatGPT（gpt-3.5-turbo）

## 概述

ChatGPT是[[open-ai|OpenAI]]基于GPT-3.5（Generative Pre-trained Transformer 3.5）架构推出的大语言模型，于2022年11月30日发布。该模型在大量文本数据语料库上进行深度训练，旨在深入掌握自然语言的细微结构与复杂模式，被誉为"自然语言处理史上最强的模型"。

## 关键能力来源

1. **强大的基座大模型能力**（InstructGPT）
2. **高质量的真实数据**（干净且丰富）
3. **强化学习**（PPO算法）：通过人类反馈的强化学习（RLHF），使模型从命令驱动转向意图驱动

## 在本研究中的应用

华安金工使用gpt-3.5-turbo版本，通过Python API（chat.completions接口）对24万条A股分析师研报标题进行情感评分：

- **评分体系**：1-10连续分数（5分为中性），突破传统NLP模型仅输出离散值的局限
- **Temperature设置**：0.5（偏保守，减少随机性）
- **调用策略**：批量请求（每次15-20条标题），只返回评分结果
- **成本效率**：24万条数据总成本约500元人民币，耗时约15小时
- **Token限制**：gpt-3.5-turbo最大4096 tokens；输入$0.0015/1k tokens，输出$0.002/1k tokens

## 相对BERT的优势

在金融文本情感分析场景中，ChatGPT相比[[bert-mo-xing|BERT]]模型展现出显著优势：

- 输出连续分数而非离散值（+1, -1, 0），区分度更高
- 能精准识别评价主体（区分"业绩超预期"与"成本超预期"）
- 具备上下文语义理解能力，不会被孤立关键词误导
- 评分与人类直觉高度一致，具有连续性和稳定性

## 局限性

- 训练数据截至2021年9月，与回测期存在重叠，存在潜在前视偏差争议
- 并非专门为金融领域优化
- 中文文本的token数量高于实际字数，影响成本效率
