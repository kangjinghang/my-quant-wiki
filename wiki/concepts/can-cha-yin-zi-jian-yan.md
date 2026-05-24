---
type: concept
title: 残差因子检验
created: 2025-07-27
updated: 2025-07-27
tags: [因子检验, 因子正交, 信息增量, DBD-GRU]
related: [dbd-gru-mo-xing, yin-zi-qie-ge-lun]
sources: ["[202507271017]因子切割论与深度学习的结合应用开源金工.md"]
---
# 残差因子检验

残差因子检验是[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]在[[dbd-gru-mo-xing|DBD-GRU模型]]研究中用于验证模型信息增量的关键方法。

## 检验方法

1. 将DBD-GRU因子分别对切割论因子和GRU因子作截面回归，剔除两者的影响
2. 计算回归残差因子的RankIC均值
3. 作为对比，将GRU因子对DBD-GRU因子作截面回归，计算残差因子的RankIC均值

## 检验结果

### DBD-GRU因子的信息增量

DBD-GRU模型因子在剔除切割论因子与GRU模型因子后，仍有较强的预测能力（RankIC绝对值>5%），表明DBD-GRU并非切割论和GRU的简单叠加。

### GRU因子的被包含性

GRU模型因子在剔除DBD-GRU模型因子后，预测能力大幅削弱（RankIC绝对值均<2%），表明GRU因子的信息很大程度上已被DBD-GRU因子包含。

## 方法论意义

残差因子检验提供了一种严格的因子增量评估框架：
- 控制了已有因子的共线性问题
- 定量而非定性地区分"简单叠加"与"有机结合"
- 适用于任何需要验证新因子相对已有因子信息增量的场景
