---
type: source
title: "逐鹿Alpha专题报告（二十二）——Factor Zoo II 基本面因子挖掘统一框架"
created: 2024-08-09
updated: 2024-08-09
tags: [因子挖掘, 基本面因子, 遗传规划, 统一框架, 逐鹿Alpha]
related: [ji-ben-mian-yin-zi-wa-jue-tong-yi-kuang-jia, zhong-xin-jian-tou-jin-gong-ji-jin-yan-jiu-tuan-dui, yin-zi-xiang-guan-xing-cheng-fa-ji-zhi, liu-shi-ji-suan, shuang-ceng-yin-zi-ji-suan-jie-gou, liang-gang-zi-dong-hua-chu-li]
sources: ["[202408090831]逐鹿Alpha专题报告二十二FactorZooII基本面因子挖掘统一框架.md"]
authors: [姚紫薇, 王超]
year: 2024
url: ""
venue: 中信建投证券
---
# 逐鹿Alpha专题报告（二十二）——Factor Zoo II 基本面因子挖掘统一框架

## 概述

本文是中信建投金工及基金研究团队"逐鹿Alpha"系列专题报告的第二十二篇，也是Factor Zoo系列的第二篇。报告将先前系列基本面因子挖掘的算法（包括AlphaZero、OpenFE、领域知识方法）进行统一整合与优化，构建了[[ji-ben-mian-yin-zi-wa-jue-tong-yi-kuang-jia|基本面因子挖掘统一框架]]。

## 核心贡献

1. **双层因子计算结构**：第一层处理原始财务数据（转单季度、TTM等），第二层通过PIT隐式转换实现高低频数据融合。详见[[shuang-ceng-yin-zi-ji-suan-jie-gou]]。
2. **量纲自动化处理**：为数据赋予物理量纲（货币、无量纲），限制算子输入输出规则，防止生成无意义因子。详见[[liang-gang-zi-dong-hua-chu-li]]。
3. **因子相关性惩罚机制**：在适应度函数中引入相关性惩罚项，促进因子多样性。详见[[yin-zi-xiang-guan-xing-cheng-fa-ji-zhi]]。
4. **底层计算优化**：结合Cython与[[liu-shi-ji-suan|流式计算]]，`ts_regression_slope`算子效率提升116倍。

## 实验结果

基于2014年至2024年5月全市场数据，种群大小1000、进化20轮，最终筛选出4个低相关性基本面因子：

| 因子 | 描述 | IC | IR |
|------|------|------|------|
| 因子一 | 公司增长和利润率的长期波动率 | -0.0467 | 1.9615 |
| 因子二 | 估值指标的可解释性（回归残差） | 0.0567 | 1.4513 |
| 因子三 | 8期平均盈余公积金/总市值（类PE估值因子） | 0.0537 | 1.2734 |
| 因子四 | 2个月变化率（盈余公积金/总市值） | 0.0720 | 1.6311 |

其中因子三和因子四与[[gu-zhi-yin-zi-ep-bp|估值因子（EP/BP）]]具有内在关联，以盈余公积金替代净利润构建类PE指标。

## 与现有研究的关系

- 框架整合了此前AlphaZero（启发式进化算法）和OpenFE（枚举法Expand-And-Reduce）两种方法论
- 因子筛选采用[[ic-xiang-guan-xing-yu-yin-zi-zhi-xiang-guan-xing|IC相关性]]替代传统因子值截面相关性进行去重
- 与[[dong-tai-jia-zhi-tou-zi|动态价值投资]]理念一致，因子四本质上捕捉的是估值因子的变化率
