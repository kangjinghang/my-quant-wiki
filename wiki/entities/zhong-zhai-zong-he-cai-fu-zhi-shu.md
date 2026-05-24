---
type: entity
title: 中债-综合财富指数（CBA00201）
created: 2022-11-25
updated: 2026-05-23
tags: [指数, 债券, 基准指数]
related: ["zhong-zheng-zhuan-zhai-zhi-shu", "gu-zhai-xiang-guan-xing", "zhong-zheng-quan-zhi", "ji-jin-chi-cang-hai-yuan-liang-bu-fa", "ji-jin-yue-du-hang-ye-bao-lu-ce-suan"]
sources: ["[202211250954", "[202503162017"]国君配置基金持仓还原在行业轮动上的应用行业配置研究系列07.md", "[202503162017]多资产相关性研究量化资产配置系列之二.md"]
---
# 中债-综合财富指数（CBA00201）

中央国债登记结算公司编制的债券综合指数，反映中国债券市场整体走势，考虑利息再投资。

## 在基金持仓还原中的应用

在[[ji-jin-chi-cang-hai-yuan-liang-bu-fa|基金持仓还原"两步法"]]的最优化拟合环节中，用作纯债部分收益率（BRt）的代理变量。基金季报披露纯债投资比例ωb后，以该指数日度收益率乘以比例，从基金总收益中剥离债券部分贡献，从而更准确地拟合股票持仓组合。

同样在[[ji-jin-yue-du-hang-ye-bao-lu-ce-suan|带约束Lasso回归]]模型中作为债券收益率的回归元。

## 在股债相关性研究中的应用

在[[gu-zhai-xiang-guan-xing|股债相关性]]研究中，与[[zhong-zheng-quan-zhi|中证全指]]配对，作为债券资产的代理变量。