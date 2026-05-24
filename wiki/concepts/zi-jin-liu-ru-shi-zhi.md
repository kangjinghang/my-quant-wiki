---
type: concept
title: 资金流入/市值
created: 2024-09-24
updated: 2024-09-24
tags: [因子, ETF, 资金流, 行业轮动]
related: [etf-zi-jin-liu, chi-cang-zhan-bi-bian-dong, xing-ye-lun-dong, kai-yuan-zheng-quan-jin-gong-tuan-dui]
sources: ["[202409240755]如何使用ETF资金流指导投资开源金工.md"]
---
# 资金流入/市值

## 定义

资金流入/市值是衡量[[etf-zi-jin-liu|ETF资金流]]的核心指标之一，定义为ETF在某股票上的资金流入金额除以该股票的流通市值。

该指标直接反映了ETF资金净流入对个股或行业的相对影响力度。

## 表现特征

- **最优回看参数**：20个交易日
- **因子方向**：负向（资金流入越多→未来收益越低）
- **行业轮动表现**：
  - 一级行业三分组年化多空收益：17.32%
  - 二级行业三分组年化多空收益：11.68%
- **对回看参数敏感度较低**：5-60日参数下均有效

## 适用场景

[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]推荐将20日资金流入/市值因子用于**[[xing-ye-lun-dong|行业轮动]]**，且使用[[fei-kuan-ji-etf|非宽基ETF]]、高集中度、高换手率ETF计算效果最优。

非宽基ETF以行业主题类ETF为主，更利于投资者直接使用其对相关行业表达交易观点，因此在行业层面的预测能力（RankICIR）明显更强。这一发现与[[yin-zi-qie-ge-lun|因子切割论]]的方法论一致——通过分类切分可以揭示因子的精细结构。