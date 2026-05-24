---
type: concept
title: 热度指标（基于PCA）
created: 2026-01-20
updated: 2026-01-20
tags: [PCA, 系统性风险, 交易热度, 主成分分析]
related: [jiao-yi-re-du-jian-kong-ti-xi, yong-ji-du-zhi-biao-zu]
sources: ["[202601201310]广发金工交易热度监控体系探讨.md"]
---
# 热度指标（基于PCA）

[[guang-fa-jin-gong|广发金工]]在[[jiao-yi-re-du-jian-kong-ti-xi|交易热度监控体系]]中最具创新性的指标，基于主成分分析（PCA）衡量单一行业对市场系统性风险的贡献度，从而反映其交易热度。

## 计算逻辑

$$\text{热度}_j = \sum_{m=1}^{n}\left[\frac{\sigma^2_m \cdot \text{AR}_m}{\sum_{m=1}^{n}\text{AR}_m}\right] \cdot \frac{|EV^j_m|}{\sum_{j=1}^{N}|EV^j_m|}$$

其中：
- N为行业总数量，n为主成分数量
- $\sigma^2_m$为第m个主成分的方差
- $\sigma^2_j$为第j个行业自身收益率方差
- $EV^j_m$为第m个主成分对应特征向量在第j个行业上的暴露
- 吸收比率（AR）分子为主成分解释的风险，分母为市场总风险

## 经济学含义

- 指标越高 → 该行业对解释市场共同风险的主导因素贡献越大 → 交易越集中和拥挤
- 本质上将PCA中"哪些行业驱动了系统性风险"的信息提取为单一热度数值

## 创新意义

- 传统PCA用于降维或因子提取，此处创造性地将PCA特征向量暴露与行业方差结构结合，构建板块级"热度"度量
- 与传统的资金流向指标（如[[bei-xiang-zi-jin|北向资金]]）可能有互补性，有待进一步验证