---
type: entity
title: Optuna
created: 2025-09-08
updated: 2025-09-08
tags: [超参数优化, 开源工具, 自动化机器学习]
related: [pegformer-mo-xing, fen-zhong-yin-zi-mo-xing]
sources: ["[202509080930]逐鹿Alpha专题报告二十八分钟因子模型.md"]
---
# Optuna

Optuna是一个开源的自动超参数优化框架，支持高效的搜索算法和早停机制。在[[pegformer-mo-xing|pegformer模型]]的开发中，用于对模型超参数进行快速优化。

## 在pegformer中的应用

使用小样本对pegformer进行超参快速优化，优化参数包括：
- Patch长度
- Patch滚动间隔
- Transformer层数
- 特征长度
- 多头数目