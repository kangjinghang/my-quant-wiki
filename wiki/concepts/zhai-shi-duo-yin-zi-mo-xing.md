---
type: concept
title: 债市多因子模型
created: 2022-05-29
updated: 2022-05-29
tags: [债券, 多因子模型, 因子投资, 量化框架]
related: [qi-xian-yin-zi-lms, xin-yong-yin-zi-gmp, dong-liang-yin-zi-hmw, zhai-ji-feng-xian-gui-yin, fama-french-carhart-kuang-jia]
sources: ["[202205291421]中金固收量化债市多因子探究基于Python实践.md"]
---
# 债市多因子模型

以期限、信用、动量三大非市场因子加市场因子构建的债市四因子模型，由[[zhong-jin-gu-shou|中金固收]]团队于2022年提出，参照[[fama-french-carhart-kuang-jia|Fama-French-Carhart]]四因子框架进行债券市场适配。

## 模型结构

$$R_i - R_f = \alpha_i + \beta_{i,M}(R_M - R_f) + \beta_{i,LMS} \cdot LMS + \beta_{i,GMP} \cdot GMP + \beta_{i,HMW} \cdot HMW + \epsilon_i$$

其中：
- **市场因子**：中债-新综合财富指数（CBA00101）收益率相较于一年期存款利率的超额收益
- **[[qi-xian-yin-zi-lms|期限因子LMS]]**（LongMinusShort）：基于平均待偿期划分
- **[[xin-yong-yin-zi-gmp|信用因子GMP]]**（GoodMinusPoor）：基于平均派息率划分
- **[[dong-liang-yin-zi-hmw|动量因子HMW]]**（HighMinusWeak）：基于前月涨跌幅划分

## 因子特征

1. **期限因子**存在明显周期性，非单调向上
2. **信用因子**长期暴露优势有限，与期限因子月度正相关
3. **动量因子**长期有效性最显著，与期限/信用因子呈负相关，具有天然分散价值

## 核心应用

1. **[[zhai-ji-feng-xian-gui-yin|债基风险归因]]**：对纯债基金月度收益进行回归拆解，R²普遍≥85%
2. **因子增强策略**：通过期限择时、动量控制、信用筛选的组合实现纯债层面的"固收+"

## 与股票因子模型的差异

与维基中收录的股票因子（如[[cong-ming-qian-yin-zi|聪明钱因子]]、[[apm-yin-zi-mo-xing|APM因子模型]]）相比，债市因子以低频指数数据为基础，方法论更接近传统因子投资而非高频微观结构分析。因子标的为指数而非个券，反映了个券流动性不足的客观约束。