---
type: entity
title: OpenAI
created: 2023-08-14
updated: 2023-08-14
tags: [AI公司, 大语言模型, API服务]
related: [chatgpt-gpt-3-5-turbo, da-yu-yan-mo-xing-jin-rong-qing-gan-fen-xi]
sources: ["[202308141622]华安金工ChatGPT与研报文本情绪的碰撞量化研究系列报告之十一.md"]
---
# OpenAI

## 概述

OpenAI是[[chatgpt-gpt-3-5-turbo|ChatGPT]]的开发公司，提供包括gpt-3.5-turbo、gpt-4等多个模型的API服务。用户可通过Python调用模型接口（chat.completions）进行对话任务。

## API限制与定价（本研究时期）

| 模型 | 最大Token数 | TPM限制 | RPM限制 | 输入价格 | 输出价格 |
|------|------------|---------|---------|----------|----------|
| gpt-3.5-turbo | 4096 | 90,000 | 3,500 | $0.0015/1k | $0.002/1k |
| gpt-4 | 8192 | — | — | — | — |

## 在量化研究中的角色

OpenAI的API服务使得大规模自动化文本分析成为可能。华安金工通过批量调用gpt-3.5-turbo API，以约500元人民币的成本完成了24万条研报标题的情感评分，验证了大语言模型在金融量化研究中的实用价值。
