---
type: concept
title: 自注意力机制
created: 2023-06-01
updated: 2023-06-01
tags: [深度学习, 注意力机制, Transformer, NLP]
related: [transformer-jia-gou, liang-jie-shen-du-xue-xi-xuan-gu]
sources: ["[202306011130]Transformer架构下的量价选股策略ChatGPT核心算法应用于量.md"]
---
# 自注意力机制

自注意力机制（Self-Attention Mechanism）是自然语言处理中的一种核心数据处理方法，也是[[transformer-jia-gou|Transformer架构]]的基础组件，能够有效捕捉输入序列各位置之间的依赖关系。

## 工作原理

自注意力机制的计算过程如下：

1. 将输入序列分别映射为三个向量矩阵：**Query（查询）**、**Key（键）**和**Value（值）**
2. 计算Query向量与Key向量的相关性（通常通过点积运算）
3. 对相关性得分进行归一化（通常使用Softmax函数）
4. 用归一化后的权重对Value矩阵进行加权平均，得到输出结果

这一过程使得模型能够自动学习序列中每个位置应该"关注"其他哪些位置，从而捕捉长距离依赖关系。

## 多头注意力机制

多头注意力机制（Multi-Head Attention）是在自注意力基础上的扩展：

- 将自注意力计算拆分为多个并行的"头"（Head）
- 每个头独立学习不同的注意力模式
- 最终将各头的输出拼接并线性变换为最终结果
- 优势在于提高训练效率和模型的表征能力，使模型能同时关注不同类型的关系模式

## 在量化投资中的角色

在[[guang-fa-jin-rong-gong-cheng-yan-jiu|广发金融工程研究]]的[[liang-jie-shen-du-xue-xi-xuan-gu|量价深度学习选股]]策略中，自注意力机制被用于捕捉个股价量时序数据中的隐含模式——模型通过学习涨跌幅和换手率序列中不同时间步之间的关联性，提取对预测未来涨跌有用的特征。

## 与传统方法的关系

自注意力机制与维基中已有的[[zhi-qing-jiao-yi-gai-lv-pin|知情交易概率（PIN）]]存在概念关联——两者都试图从市场交易数据中提取"谁在关注什么"的信息，但PIN基于参数模型估计，而自注意力通过端到端学习自动发现关注模式。