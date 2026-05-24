---
type: entity
title: pegformer模型
created: 2025-09-08
updated: 2025-09-08
tags: [深度学习, 时序模型, Transformer, GRU, 中信建投]
related: [fen-zhong-yin-zi-mo-xing, ji-cheng-xue-xi-kuang-jia, lightgbm, patch-embedding, zeng-liang-xue-xi]
sources: ["[202509080930]逐鹿Alpha专题报告二十八分钟因子模型.md"]
---
# pegformer模型

中信建投金工及基金研究团队自研的深度学习时序模型，核心结构为"Patch Embedding + GRU + Transformer"，旨在高效捕捉金融时间序列中复杂的动态依赖关系。

## 模型架构

pegformer由三个核心组件组成：

1. **[[patch-embedding|Patch Embedding]]**：借鉴Vision Transformer（ViT）思想，将长时序数据切分为连续且不重叠的"片段（Patches）"，每个片段通过共享嵌入层映射为高维向量。大幅缩短输入序列长度，降低计算复杂度，同时在初始阶段捕捉局部形态特征（如"10分钟内V型反转"）。

2. **Transformer编码器**：自注意力机制评估序列中所有片段间的相互重要性，无论相距多远，捕捉全局范围内的长程依赖关系。例如发现开盘第一个小时的某个模式与收盘前走势的关键关联。

3. **GRU**：通过循环结构捕捉数据片段间的有序演化关系，将时间上的前后依赖信息隐式编码。与Transformer的全局视角形成互补。

## 输入与输出

- 输入数据格式为三维(b, t, f)：b为批处理大小，t=240（过去240分钟），f=20（筛选后的因子数量）
- 预测目标为未来60分钟收益率

## 训练策略

- 超参优化使用[[optuna|Optuna]]框架，优化参数包括patch长度、patch滚动间隔、Transformer层数、特征长度、多头数目等
- 采用[[zeng-liang-xue-xi|增量学习]]策略：初始训练后在每年用新增全年数据进行全量微调
- 学习率设为初始的1/10以防止灾难性遗忘
- 全量微调效果优于局部微调

## 设计哲学

pegformer专注于从股票历史序列中提取深层时间模式，包括传统模型难以捕捉的局部形态和全局长程依赖。与[[lightgbm|LightGBM]]在[[ji-cheng-xue-xi-kuang-jia|集成学习框架]]中互补，两者等权相加生成最终预测信号。