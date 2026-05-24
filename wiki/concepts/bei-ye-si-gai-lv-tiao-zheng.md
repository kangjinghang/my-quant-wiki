---
type: concept
title: 贝叶斯概率调整
created: 2024-08-26
updated: 2024-08-26
tags: [概率校正, 贝叶斯, 不平衡数据]
related: [qian-cai-yang, xin-yong-feng-xian-shi-bie-mo-xing]
sources: ["[202408261125]基于随机森林算法的信用风险识别模型.md"]
---
# 贝叶斯概率调整

## 定义

在使用[[qian-cai-yang|欠采样]]平衡训练集后，模型输出的预测概率会发生系统性偏移（偏高）。贝叶斯概率调整利用贝叶斯公式将模型在平衡训练集上输出的条件概率还原为真实数据分布下的条件概率。

## 数学原理

设欠采样后正样本比例为p'，真实正样本比例为p，模型输出概率为P'(positive|X)，则调整后真实概率为：

P(positive|X) = P'(positive|X) × p/p' × 1 / [P'(positive|X) × p/p' + (1-P'(positive|X)) × (1-p)/(1-p')]

## 应用效果

在[[xin-yong-feng-xian-shi-bie-mo-xing|信用风险识别模型]]中：
- **随机森林**：调整前39只债券预测概率超50%，调整后28只
- **Logistic回归**：调整前17只预测概率超50%，调整后9只