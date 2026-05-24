---
type: concept
title: LLMoE（大语言模型路由混合专家）
created: 2025-07-18
updated: 2025-07-18
tags: [大语言模型, 混合专家, 路由机制, 量化选股]
related: [hun-he-zhuan-jia-mo-xing, yu-qing-fen-zhen-tai, llm-router-gru, llm-news-yu-qing-yin-zi]
sources: ["[202507180829]华泰金工LLMRouterGRU舆情分诊台赋能AI量价因子.md"]
---
# LLMoE（大语言模型路由混合专家）

LLMoE（LLM-Based Routing in Mixture of Experts）是由Liu等人（2025）提出的创新框架，核心思想是引入预训练大语言模型（LLM）作为混合专家模型（[[hun-he-zhuan-jia-mo-xing|MoE]]）的路由器，替代传统的内生网络路由。

## 核心创新

传统MoE的路由器是网络内部学习到的线性映射函数。LLMoE将路由器模块重构为外部大模型情绪分类模块，本质上是将自训练路由变成了**冻结参数的预训练路由**。这使得模型能够解析新闻、财报等非结构化信息中的隐含关联，超越传统内生路由的能力边界。

## 在量化投资中的落地

原始LLMoE由于推理量大，仅可用于单只龙头股的收益预测。[[hua-tai-jin-gong|华泰金工]]基于LLMoE思想，拓展提出了"大模型情绪路由-专家特征提取-AI量价因子合成"的全市场端到端架构——[[llm-router-gru|LLMRouter-GRU]]。

## 分域思想的启示

LLMoE的分域思想为另类风格特征提供了天然的成长土壤。研究者无需构造复杂的另类Alpha因子，仅需对基础AI量价模块做轻量级改动，即可快速将多模态信息融入神经网络。关键洞察是：使用碎片化的新闻数据直接做出"另类Alpha"是困难的，而以此做出另类风格特征是相对容易的。

## 参考文献

Liu, K. M., & Lo, M. C. (2025). LLM-Based Routing in Mixture of Experts: A Novel Framework for Trading. arXiv preprint arXiv:2501.09636.
