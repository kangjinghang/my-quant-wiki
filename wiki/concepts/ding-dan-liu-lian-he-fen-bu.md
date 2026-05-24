---
type: concept
title: 订单流联合分布
created: 2025-12-26
updated: 2025-12-26
tags: [微观结构, 订单流, 图像化, 联合分布]
related: [level2-shu-ju-tu-xiang-hua-xuan-gu-mo-xing, fan-zhuan-yin-zi-de-wei-guan-jie-gou, zhu-dong-mai-mai-yin-zi]
sources: ["[202512261502]华泰金工基于level2数据图像的选股模型.md"]
---
# 订单流联合分布

## 概述

订单流联合分布是指将订单数据按价格区间和成交量/委托量区间两个维度 simultaneously 统计得到的二维分布。在[[level2-shu-ju-tu-xiang-hua-xuan-gu-mo-xing|Level-2数据图像化选股模型]]中，该联合分布通过图像像素值编码，每个像素位置代表特定"价格区间×量区间"组合下的订单频次。

## 与传统时序模型的理论差异

传统时序模型（如GRU、Transformer）主要学习量价数据在时间维度上的演变规律。而基于联合分布的图像模型侧重于从**价格与成交量/委托量的空间关联结构**中提取信息，能够捕捉传统时序模型无法覆盖的联合概率特征。

华泰金工的实证表明，图像模型信号与时序Transformer信号相关性仅0.6~0.7，回归残差仍有稳定选股能力，验证了联合分布视角的增量信息价值。

## 与微观结构研究脉络的关系

订单流联合分布的概念与维基已收录的多项微观结构研究密切相关：

- [[fan-zhuan-yin-zi-de-wei-guan-jie-gou|反转因子的微观结构]]：揭示大单成交是反转之力的微观来源
- [[zhu-dong-mai-mai-yin-zi|主动买卖因子]]：订单流中的主动买卖维度是核心特征之一
- [[cong-ming-qian-yin-zi|聪明钱因子]]：同样从高频数据中提取机构交易行为信号
