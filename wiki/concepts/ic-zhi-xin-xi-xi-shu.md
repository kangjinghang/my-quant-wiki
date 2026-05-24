---
type: concept
title: "IC值（信息系数）"
created: 2023-05-30
updated: 2023-05-30
tags: [评价指标, 因子评价, 相关系数]
related: [jia-liang-fei-xian-xing-ze-shi-mo-xing, kuan-ji-zhi-shu-duo-kong-ze-shi-ce-lue]
sources: ["[202305301421]基于价量数据的非线性模型在宽基择时中的应用.md"]
---
# IC值（信息系数）

## 定义

IC（Information Coefficient）是衡量量化模型预测能力的核心评价指标，定义为模型预测值与实际收益率之间的相关系数。IC值越高，说明模型对未来收益率的预测能力越强。

## 在宽基择时中的应用

在[[liao-jing-chi-pei-zhi-tuan-dui|廖静池配置团队]]的[[jia-liang-fei-xian-xing-ze-shi-mo-xing|价量非线性择时模型]]中，各宽基指数IC值如下：

| 指数 | IC值 |
|------|------|
| [[chuang-ye-ban-zhi|创业板指]] | 14.13% |
| [[guo-zheng-2000-zhi-shu|国证2000]] | 12.42% |
| [[hu-shen-300-zhi-shu|沪深300]] | >10% |
| [[zhong-zheng-1000-zhi-shu|中证1000]] | 8.28% |

## 一般标准

在量化研究中，IC值超过5%通常被视为具有预测能力，超过10%则属于较强的预测信号。本文模型在多数宽基指数上IC值超过8%，表明价量非线性模型具有较好的时序预测能力。