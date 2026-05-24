---
type: entity
title: ChatGPT与GPT系列模型
created: 2023-11-16
updated: 2023-11-16
tags: [大语言模型, 产品, OpenAI, 人工智能]
related: [openai, da-yu-yan-mo-xing, transformer-jia-gou, rlhf, zhi-neng-yong-xian]
sources: ["[202311161714]从RNN到ChatGPT大模型的发展与应用上.md"]
---
# ChatGPT与GPT系列模型

[[openai|OpenAI]]开发的生成式预训练Transformer模型系列，是[[da-yu-yan-mo-xing|大语言模型]]领域的标志性产品。

## 模型演进

### GPT-1（2018年）
- 基于[[transformer-jia-gou|Transformer]]解码器构建
- 采用"预训练+微调"范式
- 首次提出通用预训练语言模型的思路

### GPT-2（2019年）
- 参数量增至15亿
- 放弃下游任务微调，探索zero-shot能力
- 论文标题"Language Models are Unsupervised Multitask Learners"体现了其核心理念

### GPT-3（2020年）
- 参数量达到1750亿
- 展现出[[zhi-neng-yong-xian|智能涌现]]能力
- 提出[[ti-shi-xue-xi|上下文学习]]（In-Context Learning）：zero-shot、one-shot、few-shot
- 引领NLP"第四范式"——"预训练+提示+预测"

### GPT-3.5系列
- **code-davinci-002**：代码训练+指令微调的结合体，被认为是功能最强的GPT-3.5版本
- **text-davinci-002**：经有监督指令微调，更符合人类表达习惯
- 新增涌现能力：响应人类指令、泛化到未见任务、使用[[si-wei-lian|思维链]]进行复杂推理

### ChatGPT（2022年）
- 基于GPT-3.5经[[rlhf|RLHF]]训练
- 新增能力：遵循人类价值观生成安全回答、拒绝超出知识范围的问题、多轮对话
- 存在"对齐税"：RLHF在提升安全性的同时牺牲了部分上下文学习性能

### GPT-4（2023年）
- 参数规模达万亿以上
- 发展为多模态大模型，可处理图像、语音、文本等