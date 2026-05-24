---
type: entity
title: captum
created: 2023-11-19
updated: 2023-11-19
tags: [工具, 可解释性, 深度学习, PyTorch]
related: [pytorch, ke-jie-shi-xing-fen-xi, dqn-mo-xing, qiang-hua-xue-xi]
sources: ["[202311191427]中金转债择时体系2强化学习的逐步实现.md"]
---
# captum

## 概述

captum是PyTorch官方的可解释性库（interpretability library），提供多种归因分析方法，帮助理解深度学习模型的决策逻辑。在可转债择时场景中，[[zhong-jin-gu-shou|中金固收]]团队使用captum的Integrated Gradients方法量化各择时指标对仓位决策的贡献度。

## 在转债择时中的应用

[[ke-jie-shi-xing-fen-xi|可解释性分析]]在此场景中的核心价值在于：市场整体择时训练数据匮乏，即便控制了过拟合，仍需通过归因分析增强模型的可信度和参考价值。

### 应用示例

以2023年9月28日为基线，分析11月初看多决策的驱动因素：
- **均价下降**：最大的贡献因素
- **甜点数大幅提高**：转债投资机会显著提升
- 其他指标贡献相对较小

### 代码结构

```python
from captum.attr import IntegratedGrades

ig = IntegratedGradients(agent.net)
attributions = ig.attribute(state, baseline, target=1)
```

## 关联

- 依赖[[pytorch|PyTorch]]框架运行
- 是[[ke-jie-shi-xing-fen-xi|可解释性分析]]的具体实现工具
- 为[[dqn-mo-xing|DQN]]模型的实用化提供关键支撑