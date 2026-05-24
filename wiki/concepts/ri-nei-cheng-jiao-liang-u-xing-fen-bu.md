---
type: concept
title: 日内成交量U型分布
created: 2025-07-20
updated: 2025-07-20
tags: [高频数据, 成交量, 市场特征]
related: [feng-ling-gu-cheng-jiao-liang-hua-fen, gao-pin-shu-ju-di-pin-yin-zi, zhu-bi-cheng-jiao-jin-e-fen-bu]
sources: ["[202507201731]高频成交量的峰岭谷信息开源金工.md"]
---
# 日内成交量U型分布

**A股日内分钟成交量的时间分布特征**，表现为"头尾高、中间低"的U型曲线。

## 基本特征

- **开盘时段（9:30-10:00）**：成交量处于全天高位
- **午间时段（10:00-13:00）**：成交量逐步回落至低位
- **收盘时段（14:00-15:00）**：成交量再次攀升至高位

## 研究意义

U型分布是[[feng-ling-gu-cheng-jiao-liang-hua-fen|峰岭谷成交量划分]]方法的设计前提。由于不同时点的成交量基准水平差异显著，不能使用绝对成交量阈值进行状态划分，而需要基于过去20日同一时点的历史分布进行标准化处理。

这一分布特征也反映了A股投资者行为的时段性规律：开盘和收盘时段信息密集、交易活跃，午间时段则相对平淡。[[cong-ming-qian-yin-zi|聪明钱因子]]和[[feng-ling-gu-cheng-jiao-liang-hua-fen|峰岭谷因子]]均利用了这一日内分布信息。