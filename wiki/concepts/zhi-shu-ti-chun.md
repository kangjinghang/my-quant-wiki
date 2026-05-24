---
type: concept
title: 指数提纯
created: 2021-03-07
updated: 2021-03-07
tags: [统计方法, 回归分析, 风格分析]
related: [fen-bu-guo-lv-ce-suan, duo-chong-gong-xian-xing]
sources: ["[202103071445]中金固收固收固收们也换风格了吗兼论固收基金风格的分步过滤测算及Pytho.md"]
---
# 指数提纯

**指数提纯**是[[fen-bu-guo-lv-ce-suan|分步过滤测算]]方法中的关键步骤，指用主风格指数对其他候选指数进行回归后取残差，以消除非主风格指数中包含的主风格成分，从而解决[[duo-chong-gong-xian-xing|多重共线性]]问题。

## 操作方法

设 $R_{mk}$ 为主风格指数，$R_{mj}$ 为其他候选指数，则提纯过程为：

$$R_{mj}' = R_{mj} - c_j \cdot R_{mk}$$

其中 $c_j$ 通过无截距的一元线性回归（$R_{mj} = c_j \cdot R_{mk} + e$）获得。

提纯后的 $R_{mj}'$ 已消除了与 $R_{mk}$ 的线性相关部分，在后续多元回归中不会与主风格指数产生共线性干扰。

## 同步操作

在提纯候选指数的同时，也需要对因变量（基金净值回报）进行同步提纯：

$$R_i' = R_i - \beta_k \cdot R_{mk} - \alpha$$

这确保了后续回归的自变量和因变量都已剔除主风格的影响，回归结果仅解释"主风格无法覆盖的剩余部分"。

## 实现工具

使用 [[sklearn|sklearn]] 的 `LinearRegression(fit_intercept=False)` 进行无截距回归，代码简洁高效。
