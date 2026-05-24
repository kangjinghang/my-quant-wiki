---
type: concept
title: 利率敏感性久期反推法
created: 2024-12-13
updated: 2024-12-13
tags: [固收, 久期, 利率敏感性, 基金报告]
related: [xiu-zheng-jiu-qi, chun-zhai-ji-jin-jiu-qi-gu-suan]
sources: ["[202412130839]华泰金工回归法估计纯债基金久期.md"]
---
# 利率敏感性久期反推法

## 定义

利用基金半年报/年报中披露的利率风险敏感性分析数据，联立方程求解[[xiu-zheng-jiu-qi|修正久期]]与凸度的方法。

## 计算原理

对修正久期公式进行二阶泰勒展开：

$$\frac{\Delta P}{P} \approx -D_{mod} \cdot \Delta r + \frac{1}{2} C \cdot (\Delta r)^2$$

基金年报中披露利率变动±25bp时的资产净值变化值，由此得到两个方程：

- 利率下降25bp：$\Delta P_{down}/P = -D_{mod} \cdot (-0.0025) + \frac{1}{2} C \cdot (0.0025)^2$
- 利率上升25bp：$\Delta P_{up}/P = -D_{mod} \cdot (0.0025) + \frac{1}{2} C \cdot (0.0025)^2$

两式相减即可解出修正久期 $D_{mod}$。

## 应用价值

- **"真实久期"标签来源**：此方法是获取纯债基金"真实久期"的主要途径，作为[[chun-zhai-ji-jin-jiu-qi-gu-suan|久期估算模型]]的训练标签和评价基准
- **数据频率**：仅半年度可得，且存在报告发布滞后
- **Wind字段**：可通过"基金组合久期(基于利率风险计算)"字段直接获取

## 示例

以易方达安心回报A（110027.OF）2023年年报为例，通过此方法解得修正久期 $D_{mod} = 1.6606$。