---
type: source
title: "华泰金工 | LLMRouter-GRU：舆情分诊台赋能AI量价因子"
created: 2025-07-18
updated: 2025-07-18
tags: [华泰金工, 大语言模型, 混合专家模型, 舆情分析, AI量价因子, 指数增强]
related: [hua-tai-jin-gong, llm-router-gru, hun-he-zhuan-jia-mo-xing, yu-qing-fen-zhen-tai, llm-news-yu-qing-yin-zi]
sources: ["[202507180829]华泰金工LLMRouterGRU舆情分诊台赋能AI量价因子.md"]
authors: [林晓明, 何康, 徐特, 孙浩然]
year: 2025
venue: 华泰证券金融工程
---
# 华泰金工 | LLMRouter-GRU：舆情分诊台赋能AI量价因子

## 摘要

本研究提出LLMRouter-GRU神经网络，将大语言模型（LLM）对新闻舆情的情感分析能力引入AI量价模型，构建"舆情分诊台"。核心创新在于借鉴[[llmo-e|LLMoE]]思想，将预训练LLM作为"智能分诊台"，使用舆情因子替代内生路由器，通过情绪三分位离散化实现稀疏路由，每个样本仅激活一个专注该情绪风格的GRU专家，实现"情绪分域，量价建模"。

## 核心发现

1. **LLM-News舆情因子**：基于GLM-4-9B、Qwen2-7B、InternLM2-7B三组大模型构建，Alpha属性不强但风格特征清晰，适合作为分诊依据而非直接交易信号。
2. **稀疏路由优于稠密路由**：稀疏路由通过情绪三分位离散化（k=1），显著降低计算成本并避免过拟合风险。
3. **指数增强实证提升**：在2022-12-30至2025-06-30回测中，沪深300增强年化超额提升3.0pct，中证500提升2.2pct，红利增强提升2.1pct，成长增强提升3.7pct，中证1000提升0.9pct。
4. **简单特征拼接无效**：将舆情因子作为普通特征直接输入GRU基本不奏效，验证了分域建模的必要性。

## 数据与方法

- **数据来源**：[[da-zhi-hui-cai-hui|大智慧财汇]]新闻舆情数据库，2017-01-01至2025-06-30
- **LLM基座**：[[glm-4-9b|GLM-4-9B]]、[[qwen2-7b|Qwen2-7B]]、[[intern-lm2-7b|InternLM2-7B]]，三模型取平均
- **标注规模**：超过1000万条带情绪标签的新闻数据
- **GRU基座**：GRUa（含注意力机制）与GRUb（简单GRU）双重验证
- **损失函数**：IC（信息系数）

## 风险与局限

- LLM训练数据截止2024年6月底，存在潜在未来函数风险（作者论证风险可控）
- 舆情因子在小市值股票（中证1000）覆盖度低，策略提升有限
- LLM推理随机性差异率<1.5%
- 神经网络存在过拟合风险

## 参考文献

Liu, K. M., & Lo, M. C. (2025). LLM-Based Routing in Mixture of Experts: A Novel Framework for Trading. arXiv preprint arXiv:2501.09636.
