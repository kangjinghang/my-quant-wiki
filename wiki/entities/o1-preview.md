---
type: entity
title: o1-preview
created: 2025-03-25
updated: 2025-03-25
tags: [大语言模型, OpenAI, 因子生成]
related: [openai, gpt-yin-zi-gong-chang]
sources: ["[202503252259]华泰金工多角度改进高频量价选股模型.md"]
---
# o1-preview

## 简介

[[openai|OpenAI]]开发的大语言模型，训练截止日期为2024年9月12日。在[[hua-tai-jin-gong|华泰金工]]的[[gpt-yin-zi-gong-chang|GPT因子工厂]]框架中，o1-preview被用于自动生成高频量价选股因子。

## 在因子生成中的应用

o1-preview分别基于三类高频数据各生成100个因子：

1. **分钟线因子**（100个）：刻画日内收益、价格波动、成交分布、量价相关性等特征
2. **[[deng-liang-k-xian|等量K线]]因子**（100个）：反映均匀成交量下的价格趋势、价格波动、收益分布等特征
3. **[[tick-shu-ju|tick数据]]因子**（100个）：捕捉流动性、订单不平衡等特征

## 未来信息风险

由于o1-preview训练截止日期为2024-09-12，此后时段可视为严格的样本外时段，在一定程度上缓解了未来信息泄露风险，但无法完全排除。
