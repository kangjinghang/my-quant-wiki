---
type: entity
title: Qwen3-8B（通义千问开源大语言模型）
created: 2025-06-12
updated: 2025-06-12
tags: [大语言模型, 开源模型, 通义千问, LLM]
related: [llm-fadt-ce-lue, hua-tai-jin-gong, da-mo-xing-wen-ben-zhong-gou]
sources: ["[202506120730]华泰金工LLMFADT大模型增强文本选股.md"]
---
# Qwen3-8B

通义千问（Qwen）团队推出的开源大语言模型，属于Qwen3系列的80亿参数版本。在[[llm-fadt-ce-lue|LLM-FADT策略]]中作为核心文本重构引擎使用。

## 模型特点

- **双思考模式**：支持"快思考"（快速响应）和"慢思考"（逐步推理）两种模式，用户可根据任务复杂度灵活选择
- **家族性能**：Qwen3系列旗舰版（235B-A22B）在代码、数学、通用能力上可与DeepSeek-R1、o1、o3-mini、Grok-3、Gemini-2.5-Pro等顶级模型相媲美
- **开源可用**：作为开源模型，可在本地部署，避免敏感金融数据泄露风险

## 在LLM-FADT中的应用

- 选择8B参数版本以兼顾模型效果与运行效率
- 限定为"快思考"模式以处理大量研报文本
- 对原始分析师研报进行五角度重构：标题新解、行情催化剂、"言外之意"、潜在风险、收益指引

## 参考文献

Yang, A., Li, A., Yang, B., et al. (2025). Qwen3 technical report. arXiv preprint arXiv:2505.09388.