---
type: entity
title: GPT系列模型
created: 2023-03-26
updated: 2023-03-26
tags: [大语言模型, Transformer, OpenAI, 人工智能]
related: [openai, rlhf, few-shot-zero-shot-xue-xi, da-mo-xing-ou-he]
sources: ["[202303261005]华泰金工GPT量化投资.md"]
---
# GPT系列模型

[[openai|OpenAI]]开发的大规模预训练语言模型系列，涵盖GPT、GPT-2、GPT-3、GPT-4及ChatGPT，是自然语言处理领域最具影响力的技术路线之一。

## 技术演进

### GPT（2018）
- 单向表征的自回归语言模型，采用Masked Multi-Head Attention
- "无监督预训练+有监督微调"两阶段范式
- 参数量约1.17亿，12层Transformer

### GPT-2（2019）
- 参数量增至15亿
- 开创性引入[[few-shot-zero-shot-xue-xi|Zero-shot]]技术，尝试不微调即处理各类NLP任务
- 逐渐抛弃预训练+微调范式

### GPT-3（2020）
- 参数量达1750亿，96层Transformer
- 引入[[few-shot-zero-shot-xue-xi|Few-shot / One-shot]]技术，更接近人类思维模式
- 论文标题"Language Models are Few-Shot Learners"标志着免微调路线的成熟

### InstructGPT（2022）
- 使用[[rlhf|RLHF]]三步训练法（SFT→打分模型→PPO强化学习）
- 关键发现：13亿参数PPO模型表现远优于1750亿参数的GPT-3 SFT模型
- 证明RLHF可充分利用有限标注数据

### ChatGPT（2022）
- 基于GPT-3.5，使用RLHF训练的人机对话应用
- 方法论上回归微调路线，与GPT-3的免微调目标形成矛盾
- 站在GPT-3"巨人肩膀"上的偏应用研究

### GPT-4（2023）
- 升级为语言+图像多模态模型
- 参数量及训练细节未公开
- 实现了视觉区与语言区的初步[[da-mo-xing-ou-he|耦合]]

## 与量化投资的方法论差异

华泰金工明确指出GPT与量化投资存在三点根本差异：
1. **生成与预测**：GPT核心能力在于生成，量化投资重在预测（存在可证伪的预测目标）
2. **信噪比差异**：语言文本信噪比高（完形填空可做），金融序列信噪比极低
3. **时变博弈**：金融市场规律具有时变特性，大模型在低信噪比场景下的能力有待检验