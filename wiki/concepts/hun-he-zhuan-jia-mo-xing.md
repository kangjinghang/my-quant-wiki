---
type: concept
title: 混合专家模型（MoE）
created: 2025-07-18
updated: 2025-07-18
tags: [深度学习, 神经网络架构, 混合专家, 大语言模型]
related: [llmo-e, yu-qing-fen-zhen-tai, xi-shu-lu-you-yu-chou-mi-lu-you, llm-router-gru]
sources: ["[202507180829]华泰金工LLMRouterGRU舆情分诊台赋能AI量价因子.md"]
---
# 混合专家模型（MoE）

混合专家模型（Mixture of Experts, MoE）是一种神经网络架构范式，其核心思想类似于三甲医院的"分诊系统"：

1. **专家**：模型被分割为多个小型神经网络，每个专家专注处理特定类型的数据模式
2. **路由器**：一个轻量级路由模块根据输入数据的特点，动态选择最相关的1-2个专家参与计算

## 技术背景

MoE架构在DeepSeek、GPT-4等顶尖大模型的技术白皮书中频繁出现，已成为大规模语言模型训练的关键技术之一。其优势在于通过条件计算（conditional computation）实现模型容量的扩展，而计算成本仅线性增长。

## 传统MoE

传统MoE架构以内生网络作为路由器，数学表达为 g(x) = softmax(Wx)，其中W为线性路由层的网络参数。路由决策与模型主体共享同一输入空间。

## 在量化投资中的应用

[[hua-tai-jin-gong|华泰金工]]在[[llm-router-gru|LLMRouter-GRU]]研究中发现，传统内生MoE在量化选股场景中存在局限：由于决策依据与量价信息同源，Alpha增厚空间有限，且内生路由增加了网络参数量，对时间序列预测这类小样本任务可能导致过拟合。

据此引入[[llmo-e|LLMoE]]架构，将预训练LLM作为外生路由器，使用非结构化舆情信息指导专家选择，实现"[[yu-qing-fen-zhen-tai|情绪分域，量价建模]]"。
