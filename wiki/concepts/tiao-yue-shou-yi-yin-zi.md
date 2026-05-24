---
type: concept
title: 跳跃收益因子
created: 2024-09-02
updated: 2024-09-02
tags: [量化因子, 跳跃, 反转, IC分析]
related: [gu-jia-tiao-yue, tiao-yue-jian-yan-tong-ji-liang, ping-jun-huan-shou-ri-nei-zheng-tiao-yue-shou-yi-yin-zi, fan-zhuan-yin-zi-de-wei-guan-jie-gou, zhu-dong-mai-mai-yin-zi, cong-ming-qian-yin-zi]
sources: ["[202409020850]招商定量深度报告巡礼之七如何识别股价跳跃.md"]
---
# 跳跃收益因子

跳跃收益因子家族是基于[[gu-jia-tiao-yue|股价跳跃]]识别结果构建的一系列量化选股因子，核心逻辑为"跳跃驱动的反转效应"。该因子家族属于[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频因子]]范式。

## 因子体系演进

### 基础因子

| 因子名称 | 定义 | IC均值 | t值 |
|---|---|---|---|
| Jump | 过去20个交易日跳跃收益之和 | -6.59% | 6.65 |
| No_Jump | 过去20个交易日非跳跃收益之和 | 0.90%（不显著） | 0.63 |

- Jump因子呈类反转特性，有效性显著强于传统MOM因子
- No_Jump因子不显著，表明扣除跳跃后A股呈现动量特征

### 方向分解因子

| 因子名称 | 定义 | IC均值 | t值 |
|---|---|---|---|
| Pos_Jump | 过去20个交易日正跳跃收益之和 | -9.50% | -7.17 |
| Neg_Jump | 过去20个交易日负跳跃收益之和 | +6.23% | 5.43 |

- 正跳跃体现投资者[[guo-du-fan-ying-yu-fan-ying-bu-zu|过度反应]]（未来反转）
- 负跳跃体现投资者反应不足（继续下跌）
- 正跳跃因子有效性强于负跳跃因子

### 隔夜/日内分解因子

| 因子名称 | 定义 | IC均值 | t值 |
|---|---|---|---|
| OC_Pos_Jump | 日内正跳跃收益之和 | -9.35% | -7.45 |
| CO_Pos_Jump | 隔夜正跳跃收益之和 | 较弱 | — |
| OC_Jump | 日内跳跃收益之和 | -7.57% | -7.82 |
| CO_Jump | 隔夜跳跃收益之和 | +1.15% | 2.17 |

- 日内跳跃信息含量高于隔夜跳跃
- 隔夜跳跃与未来收益正相关（方向相反），暗示隔夜交易者行为模式不同

### 进阶因子

| 因子名称 | 定义 | IC均值 | t值 |
|---|---|---|---|
| OC_Pos_Jump_Std | 日内正跳跃收益标准差 | -9.88% | -7.45 |
| OC_Pos_Jump_Avg | 日内正跳跃收益指数加权平均（半衰期10日） | -10.83% | -7.94 |

三个进阶因子相关性高达85%以上，故以OC_Pos_Jump_Avg为代表。

## 与其他因子的关系

- 与Max因子（最大日收益）相关性超过60%
- 与Ab_Turn（异常换手率）和MOM因子有一定相关性
- 剔除Max/Ab_Turn/MOM后，残差因子IC从-12.37%降至-7.17%，约42%信息量与已知因子重叠
- 与[[zhu-dong-mai-mai-yin-zi|主动买卖因子]]可能存在重叠（跳跃时段主动买入可能激增）
- 与[[cong-ming-qian-yin-zi|聪明钱因子]]同为分钟级数据构建因子，但逻辑不同

## 最终推荐因子

详见[[ping-jun-huan-shou-ri-nei-zheng-tiao-yue-shou-yi-yin-zi|平均换手日内正跳跃收益因子（OC_Pos_JumpT_Avg）]]。