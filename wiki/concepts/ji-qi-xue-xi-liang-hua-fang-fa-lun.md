---
type: concept
title: 机器学习量化方法论分类
created: 2022-08-09
updated: 2022-08-09
tags: [机器学习, 量化投资, 方法论, 模型驱动, 数据驱动]
related: [tu-shen-jing-wang-luo-xuan-gu-mo-xing, jian-du-xue-xi-jian-mo-liu-cheng, di-xin-zao-bi-shu-ju, ke-jie-shi-xing-ji-qi-xue-xi, dong-bei-zheng-quan-jin-rong-gong-cheng-tuan-dui]
sources: ["[202208091706]机器学习发展历程与量化投资的展望机器学习系列之一.md"]
---
# 机器学习量化方法论分类

## 定义

[[dong-bei-zheng-quan-jin-rong-gong-cheng-tuan-dui|东北金工]]在机器学习系列报告中提出的量化投资方法论三分框架，将量化研究方法分为模型驱动、数据驱动和两者结合三类。

## 三大方法论

### 1. 模型驱动（Model-driven）

- **定义**：以数学模型为核心，在假设条件下用严格的数学理论与模型进行建模
- **依赖**：闭形式解（Closed-form Solution）或数值算法（Numerical Algorithm）
- **优势**：简洁优美、解释性强
- **局限**：优美性质来自简化假设，难以描述真实关系；模型校准（Calibration）有时难以进行
- **典型应用**：衍生品定价与对冲（等价鞅测度下）、波动率建模、统计套利（协整分析）、高频交易（随机最优控制）

### 2. 数据驱动（Data-driven）

- **定义**：不事先假定或选择数学模型，通过数据集学习后直接得到结果
- **特点**：也称为无模型方法（Model-free Method），深度学习是典型代表；传统统计机器学习介于数据驱动与模型驱动之间
- **优势**：摆脱显式模型限制，无需过多假设，降低应用门槛；能捕捉复杂非线性关系
- **局限**：黑箱问题，可解释性差
- **典型应用**：深度神经网络、非线性因子合成、另类数据分析挖掘

### 3. 模型与数据驱动结合

- **路径一**：在坚实的数学模型中加入数据驱动部分，将理论上难以解决的部分交给机器学习完成
  - 示例：利用广义Feynman-Kac定理将Hamilton-Jacobi-Bellman方程转化为倒向随机微分方程（BSDE），再用深度神经网络数值求解
- **路径二**：利用数学模型的理论和思想改进数据驱动方法
  - 示例：考虑动力系统Euler差分格式构造PolyNet网络结构；基于Pontryagin's Maximum Principle的深度学习训练方法

## 核心结论

> **数据驱动的机器学习方法与模型驱动的数学方法在未来将互补融合。** 研究人员不应局限于某种方法论围墙，应接纳一切有效的方法论，融会贯通。

## 与现有维基概念的关系

本框架为理解维基中已有的各类量化策略提供了更高层次的方法论视角：
- [[cong-ming-qian-yin-zi|聪明钱因子]]、[[apm-yin-zi-mo-xing|APM因子模型]]等属于模型驱动与数据驱动之间的统计学习方法
- [[fan-zhuan-yin-zi-de-wei-guan-jie-gou|反转因子的微观结构]]研究中的[[w-shi-qie-ge|W式切割]]属于模型驱动方法
- [[tu-shen-jing-wang-luo-xuan-gu-mo-xing|ResGAT图神经网络]]则属于数据驱动方法的典型代表