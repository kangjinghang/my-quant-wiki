---
type: concept
title: WACC股权成本三源取高法
created: 2024-11-11
updated: 2024-11-11
tags: [方法论, WACC, 股权成本, 资本资产定价模型]
related: [wacc-jia-quan-ping-jun-zi-ben-cheng-ben, roic-wacc-cha-zhi, yu-qi-wai-roic-wacc-hui-bao-yin-zi]
sources: ["[202411111145]预期外ROICWACC回报因子及相关测试.md"]
---
# WACC股权成本三源取高法

## 定义

[[dong-bei-jin-gong|东北金工团队]]在[[wacc-jia-quan-ping-jun-zi-ben-cheng-ben|WACC]]计算中提出的一种股权成本（Re）估算方法：在三种不同视角的股权成本估算结果中**取最大值**作为最终股权成本。

## 三种股权成本来源

### 1. 会计成本
- 以股息率加再融资成本为依据
- 再融资成本按历史统计约1.5%-2.2%，实际计算中定为2%
- 公式：Re = 股息率 + 2%

### 2. 机会成本
包含两个维度，取孰高者：
- **可比公司投资机会**：以[[shen-wan-san-ji-hang-ye-fen-lei|申万三级行业]]为划分标准，计算可比公司三年周度CAPM的去杠杆beta和截距项，还原为目标公司的杠杆beta后推算必要报酬率
- **其他资产投资回报**：以同期十年期国债收益率为基准

### 3. 自身预期收益率
- 计算三年周度CAPM，外推基于自身历史表现的必要报酬率

## 为何取高值

传统CAPM仅表达历史结构下相对于市场的溢价，没有考虑横向的机会成本以及实际会计成本。取三源最高值确保股权成本估计不会系统性低估，更保守地衡量企业的资本要求回报率。

## 方法论价值

该方法是[[wacc-jia-quan-ping-jun-zi-ben-cheng-ben|WACC]]计算中的核心创新点，解决了单一CAPM估算可能低估股权成本的问题。通过综合考虑会计约束、行业比较和自身历史三个维度，提供了更全面的股权成本估计框架。