---
type: concept
title: IV（信息价值）
created: 2022-05-30
updated: 2022-05-30
tags: [评价指标, 特征选择, 风控模型]
related: [woe-zheng-ju-quan-zhong, fen-xiang-fa, cai-wu-zhi-liang-da-fen-mo-xing]
sources: ["[202205301200]光大金工高质量股票池构造体系Ⅱ事件型风险研究量化选股系列报告之六.md"]
---
# IV（信息价值）

## 概述

IV（Information Value，信息价值）是衡量特征预测能力的指标，源自信用评分卡模型。在[[guang-da-jin-gong|光大金工]]的[[cai-wu-zhi-liang-da-fen-mo-xing|财务质量打分模型]]中，IV用于两个核心用途：（1）评价财务指标的有效性；（2）确定[[fen-xiang-fa|分箱法]]中最优分箱数量。

## 计算公式

$$IV = \sum_{i=1}^{N} \left(\frac{Good_i}{Good_T} - \frac{Bad_i}{Bad_T}\right) \times \ln\left(\frac{Good_i / Good_T}{Bad_i / Bad_T}\right)$$

其中N为分箱个数，i表示第i个箱子，Good_i表示第i个箱内正常报表数量，Good_T表示全样本中正常报表数量，Bad同理。

## IV值与指标有效性关系

| IV范围 | 预测能力 |
|--------|---------|
| < 0.02 | 几乎无预测能力 |
| 0.02 - 0.1 | 弱预测能力 |
| 0.1 - 0.3 | 中等预测能力 |
| > 0.3 | 强预测能力 |

## 实际应用

在[[cai-wu-zhi-liang-da-fen-mo-xing|财务质量打分模型]]构建中：
- 初始筛选标准：**分箱数量为30时IV > 0.1的指标视为有效**
- 从89个财务指标中筛选出45个有效指标
- IV值与分箱数量呈正向单调关系，但分箱数量较多时IV提升有限
- 通过观察IV值随分箱数量变化的拐点确定最优分箱数（如现金比率指标在分箱数>7后IV增速显著下降）