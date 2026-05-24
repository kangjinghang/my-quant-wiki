---
type: entity
title: 通义千问
created: 2024-05-08
updated: 2026-05-23
tags: [AI模型, 大语言模型, 阿里巴巴, 开源, API, 金融应用]
related: [llama3, gpt-ru-hai, hua-tai-jin-gong, deepseek, da-yu-yan-mo-xing-ge-fen-xi-kuang-jia, zhong-xin-jian-tou-jin-gong-ji-ji-yan-jiu-tuan-dui]
sources: ["[202405081528", "[202406130936"]华泰金工GPT如海RAG与代码复现.md", "[202406130936]逐鹿Alpha专题报告二十一基于新闻研报财务技术指标的大模型个股分析框架.md"]
---
# 通义千问（Qwen）

## 概述

阿里巴巴达摩院开发的大语言模型系列，涵盖多种参数规模的版本。在[[gpt-ru-hai|GPT如海]]多模型对比测试中，Qwen 1.5（7B参数量）作为小型模型代表参与评估；同时，Qwen-max（1100亿参数）是[[da-yu-yan-mo-xing-ge-fen-xi-kuang-jia|LLM个股分析框架]]的主要使用模型。

## 模型规格

| 版本 | 参数规模 | 定位 |
|------|----------|------|
| Qwen 1.5 | 7B | 小型开源模型 |
| Qwen-max | 1100亿（110B） | 大型商业API模型 |

**Qwen-max特性：**
- **语言支持**：中文、英文等多语言
- **指令微调**：经过指令微调，在Chatbot Arena榜单排名靠前
- **应用领域**：聊天机器人、内容生成、法律问题解答、金融分析

## 费用（Qwen-max）

- 收费标准：每千token 0.04元人民币
- 单次个股查询约5000个token

## 在代码复现测试中的表现（Qwen 1.5 7B）

在[[gpt-ru-hai|GPT如海]]多模型对比测试中：

- **代码可运行性**：输出的代码无法直接运行，存在报错
- **模板遵循**：较为严格遵守代码模板
- **注释丰富度**：注释较为丰富
- **代码长度**：三个模型中输出代码最短
- **总体评价**：以小参数体量展现出一定的代码生成潜力，但距离GPT-4仍有差距

## 在金融分析中的表现（Qwen-max）

作为[[da-yu-yan-mo-xing-ge-fen-xi-kuang-jia|LLM个股分析框架]]的主模型：

- 预测"买入"时，未来一月平均超额收益（相对中证100）为**1.08%**
- 绝对收益率准确率53.33%，相对收益率准确率56%
- 预测风格偏保守，极少给出"卖出"评级

## 相关对比

- 参见[[llama3|Llama3]]，同为[[gpt-ru-hai|GPT如海]]多模型对比测试中的小型模型代表
- 与[[deepseek|Deepseek-chat]]相比，Qwen-max预测效果稍优但成本显著更高（每千token贵40倍）