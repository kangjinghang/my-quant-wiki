---
type: concept
title: 符号换手率（STR）
created: 2022-05-24
updated: 2022-05-24
tags: [技术指标, 换手率, 数理推导]
related: [jia-zhi-shou-heng-lv, shou-yi-jia-zhi-si-fen-zhuang-tai-mo-xing, qiang-du-xiu-zheng-han-shu]
sources: ["[202205241006]国君配置论指数的价值守恒律从换手率相对于收益率的通道效应说起.md"]
---
# 符号换手率（STR）

## 定义

符号换手率（Signed Turnover Rate，STR）是带方向符号的换手率，等于换手率乘以收益率的符号：

$$STR_t = Sign(R_t) \times T_t$$

其中$R_t$为收益率，$T_t$为换手率，$Sign$为符号算子。

## 在理论框架中的角色

STR是[[jia-zhi-shou-heng-lv|价值守恒律]]理论推导中的关键中间变量。市场总价值的一阶差分经过化简后，价值变化的判别条件转化为：

> **市场价值上升 ⟺ 收益率 > STR**

这一结果将原本"风马牛不相及"的价变量（收益率）和量变量（换手率）统一到了同一个判别框架中。

## 推广：强度修正符号换手率

在从单股模型推广至指数模型时，引入[[qiang-du-xiu-zheng-han-shu|强度修正函数]]λ，得到强度修正符号换手率（SMSTR）：

$$SMSTR_t = \lambda \times STR_t$$

此时市场价值上升的判别条件变为：收益率 > SMSTR。