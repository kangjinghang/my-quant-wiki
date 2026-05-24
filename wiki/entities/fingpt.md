---
type: entity
title: FinGPT
created: 2025-12-16
updated: 2025-12-16
tags: [LLM, 金融大模型, 开源, 微调]
related: [llm-liang-hua-jiao-yi, bloomberggpt, quant-4-0]
sources: ["[202512161622]2025年LLM量化交易全解析技术架构与实战案例.md"]
---
# FinGPT

FinGPT是由AI4Finance Foundation开发的开源金融大语言模型，于2023年发布（Yang et al., 2023）。其核心定位是通过开源方式降低金融LLM的应用门槛。

## 技术特点

- **低成本微调**：通过LoRA（Low-Rank Adaptation）等参数高效微调技术，实现数小时级别的模型更新，微调成本仅为传统重训练的0.1%
- **开源架构**：提供开放的金融大语言模型，使中小机构也能利用LLM技术
- **数据时效性解决方案**：通过轻量级微调机制，可以快速将最新金融数据融入模型，部分缓解LLM知识固化问题

## 应用场景

FinGPT可用于金融问答、市场情感分析、研报摘要生成等场景，是[[llm-liang-hua-jiao-yi|LLM量化交易]]技术栈中的重要工具。

## 与BloombergGPT的对比

与[[bloomberggpt|BloombergGPT]]的闭源商业路线不同，FinGPT走开源路线，降低了金融LLM的使用门槛，但在模型规模和训练数据量级上可能与商业模型存在差距。