---
type: concept
title: 后训练（Post-Training）
created: 2025-02-28
updated: 2025-02-28
tags: [大模型, 训练技术, 强化学习, AI方法论]
related: [kai-yuan-da-mo-xing, deepseek, da-mo-xing-tou-yan-ying-yong]
sources: ["[202502280758]华泰金工Deepseek投研大模型应用集锦.md"]
---
# 后训练（Post-Training）

## 定义

后训练（Post-Training）指大语言模型预训练阶段之后的全部训练过程，是"后GPT时代"的核心关键词之一。[[huatai-jin-gong|华泰金工]]认为，大模型发展已从前GPT时代以Scaling Law（规模法则）为信仰的参数堆叠阶段，转向以后训练与[[kai-yuan-da-mo-xing|开源]]为关键词的新阶段。

## 主要技术手段

后训练涵盖以下技术路径：

- **持续预训练**（Continued Pre-training）：在已有预训练模型基础上继续训练
- **任务/领域自适应训练**：针对特定任务或领域进行微调
- **知识蒸馏**：将大模型知识迁移至小模型
- **RLHF对齐**：结合强化学习技术（如PPO、DPO）对齐人类偏好

## 技术演进

以InstructGPT和Llama3.1为代表的两个大模型时代，后训练手段已出现明显差异。人类偏好数据、RLHF、数据增强正在成为新的共识。[[deepseek|DeepSeek-R1-Zero]]在强化学习训练中展现的[[顿悟时刻]]（Aha Moment）现象——模型自主学习重新评估初始方案、延长思考时间——被视为后训练技术魅力的核心例证。

## 投研意义

后训练技术的进步意味着投研机构可以在开源基座模型基础上，通过领域自适应训练和RLHF对齐，构建更贴合金融场景的专属模型，这是大模型投研应用落地的关键技术基础。