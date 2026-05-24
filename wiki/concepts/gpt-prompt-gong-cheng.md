---
type: concept
title: GPT Prompt工程
created: 2023-04-28
updated: 2023-04-28
tags: [Prompt工程, 大语言模型, GPT, 人工智能]
related: [gpt-zai-tou-yan-zhong-de-ying-yong, few-shot-xue-xi, shang-xia-wen-chuang-kou-xian-zhi, openai]
sources: ["[202304280802]华泰金工面向投资研究行业的GPT使用指南.md"]
---
# GPT Prompt工程

设计任务提示（Prompt）以引导大语言模型生成高质量回答的技术方法，是有效使用GPT等大语言模型的核心技能。

## 概述

Prompt工程是大语言模型应用中的关键环节。[[hua-tai-jin-gong|华泰金工]]在其GPT使用指南中，通过四则投研案例的实验对比，系统总结了针对代码编写和文字编写两类任务的Prompt设计经验。

## 代码编写任务的Prompt经验

1. **项目解耦**：ChatGPT难以一步到位完成复杂项目，应将项目拆解为独立子任务，逐步引导ChatGPT编写函数
2. **明确需求**：指定函数的输入变量名、类型和格式，以及输出变量名和格式
3. **查错修正**：代码出错时可提供报错信息要求ChatGPT修改，利用4096 token的上下文窗口在原有代码基础上迭代
4. **人工分工**：输入数据预处理和输出结果格式化等个性化环节，人工实现效率更高

## 文字编写任务的Prompt经验

1. **Prompt位置**：任务提示应写在输入文本的开头位置，写在结尾时ChatGPT可能无法正确理解意图（如将摘要任务误解为翻译任务）
2. **字数控制**：受[[shang-xia-wen-chuang-kou-xian-zhi|上下文窗口限制]]，每轮对话输入以约1000汉字为宜
3. **样例提供**：对于"半监督式任务"（有往期答案但无当期答案），应通过[[few-shot-xue-xi|Few-shot/One-shot学习]]提供样例，显著提升生成质量
4. **新信息注入**：训练数据截止日期之后的新信息可直接作为Prompt提供

## 跨场景普适性

这些Prompt工程经验具有跨场景的普适性，不仅适用于投研领域，也可推广至其他GPT应用场景。核心原则是：**明确意图、拆解任务、提供样例、迭代修正**。