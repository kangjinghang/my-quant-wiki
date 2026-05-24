---
type: concept
title: 变量间注意力
created: 2025-03-25
updated: 2025-03-25
tags: [注意力机制, Transformer, 变量间关系, 深度学习]
related: [itransformer-zai-liang-hua-xuan-gu-zhong-de-ying-yong, gao-pin-liang-jia-xuan-gu-mo-xing]
sources: ["[202503252259]华泰金工多角度改进高频量价选股模型.md"]
---
# 变量间注意力

## 定义

区别于传统Transformer在时间位置维度上建模注意力，变量间注意力在因子/变量维度上建模交互关系的方法论创新。传统Transformer通过多头注意力捕捉输入序列中不同时间位置间的依赖关系，而变量间注意力则关注不同变量（因子）之间的相关性。

## 实现方式

### iTransformer方式

将每个变量的完整时间序列嵌入为一个独立的token，通过自注意力机制捕捉变量间的相关性。时间维度由前馈网络处理。

### Crossformer方式

通过维度分段嵌入将时间序列转为2D向量数组，再通过两阶段注意力分别处理时间维度和变量维度。

## 在量化选股中的价值

在[[gao-pin-liang-jia-xuan-gu-mo-xing|高频量价选股模型]]中，输入是300个因子各自的时间序列。变量间注意力能够建模因子间的交互关系（如量价相关性、动量与反转的相互作用），这种信息在传统时间位置注意力中容易被忽视。

## 实证验证

[[hua-tai-jin-gong|华泰金工]]的测试结果显示：
- iTransformer在RankICIR和信息比率上优于传统Transformer
- Crossformer在多项指标上全面优于传统Transformer
- 三类模型等权集成后表现最优
