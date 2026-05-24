---
type: concept
title: 传统反转因子
created: 2022-09-04
updated: 2022-09-04
tags: [反转因子, 量化因子, 因子失效]
related: [mao-ding-fan-zhuan-yin-zi, fan-zhuan-yin-zi-de-wei-guan-jie-gou, w-shi-qie-ge]
sources: ["[202209042055]锚定反转因子构建与增强中银量化多因子选股系列三.md"]
---
# 传统反转因子

传统反转因子以过去一段时间的股价涨跌幅作为因子值，反映均值回复的投资逻辑：前期跌幅大的股票后期上涨概率大，前期涨幅大的股票后期上涨概率小。

## 公式

```
Ret_i,t = (P_T / P_{T-t}) − 1
```

## 在A股的表现

- A股因个人投资者占比较大，普遍存在追涨杀跌现象，历史上反转效应较为显著
- 但**2016年6月后表现显著变弱**，中证500成分股回测显示近5年多空累计超额收益基本为零
- 2016-2019年动量效应占据主导，反转因子持续失效

## 失效原因分析

传统因子仅关注区间端点价格的涨跌幅，**不关心区间内的股价走势和局部高低点**。这忽略了投资者普遍存在的[[mao-ding-pian-wu|锚定偏误]]——区间内的局部高低点对投资决策有至关重要的影响。

## 改进路径

| 改进方案 | 来源 | 核心方法 |
|---------|------|---------|
| [[mao-ding-fan-zhuan-yin-zi|锚定反转因子]] | [[zhong-yin-liang-hua-tuan-dui|中银量化团队]] | 以价格路径局部高低点为锚 |
| [[w-shi-qie-ge|W式切割]] | [[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]] | 基于成交金额分布切分 |
| [[fan-zhuan-yin-zi-de-wei-guan-jie-gou|微观结构分析]] | [[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]] | 大单成交微观来源 |

## 相关讨论

- [[fan-zhuan-yin-zi-de-wei-guan-jie-gou|反转之力的微观结构]]：从微观结构角度分析反转因子
- [[w-shi-qie-ge|W式切割]]：从成交金额分布角度改进反转因子