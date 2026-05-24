---
type: entity
title: Transformer模型
created: 2025-07-16
updated: 2025-07-16
tags: [深度学习, 注意力机制, 自然语言处理, 量化选股]
related: [fen-ceng-zhu-yi-li-ji-zhi, hua-tai-jin-gong]
sources: ["[202507160730]华泰金工基于逐笔成交的深度学习选股模型.md"]
---
# Transformer模型

Transformer是由Vaswani等人在2017年论文《Attention is All You Need》中提出的深度学习架构，核心创新在于自注意力（Self-Attention）机制，能够捕捉序列中任意位置之间的依赖关系。

## 在量化选股中的应用

[[hua-tai-jin-gong|华泰金工]]将Transformer应用于[[zhu-bi-cheng-jiao-shu-ju|逐笔成交数据]]的选股模型中，具体包括：

1. **时序注意力学习**：在资金流模型中学习个股过去40日的资金流时序规律
2. **跨K线注意力学习**：在改进资金流模型中学习不同类型K线（时间线、Tick线、成交量线）之间的关联
3. **跨事件注意力学习**：在改进事件驱动模型中通过[[fen-ceng-zhu-yi-li-ji-zhi|分层注意力机制]]捕捉不同事件类型的交叉关联

## 架构特点

- 输入经时序和截面标准化后进入Transformer
- 采用多头注意力机制并行捕捉多维度规律
- 最终输出未来10日超额收益的预测值
- 模型用不同随机数种子训练三次后等权集成

## 局限性

- 架构复杂，训练和推理时间较长
- 存在过拟合风险
- 对市场微观结构依赖较强