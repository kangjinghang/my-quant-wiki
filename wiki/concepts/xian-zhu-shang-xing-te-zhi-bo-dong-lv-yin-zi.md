---
type: concept
title: 显著上行特质波动率因子（JUP）
created: 2025-09-07
updated: 2025-09-07
tags: [波动率因子, 因子改进, 特质跳跃]
related: [te-zhi-bo-dong-lv-yi-xiang, xian-zhu-xin-xi-te-zhi-bo-dong-lv-yin-zi, fu-he-te-zhi-bo-dong-lv-yin-zi, ff3-mo-xing]
sources: ["[202509071457]特质波动率因子的重构.md"]
---
# 显著上行特质波动率因子（JUP）

## 定义

显著上行特质波动率因子（Jump-Up Idiosyncratic Volatility, JUP）仅选取正特质收益（上行日）计算的特质波动率。基于Lee（2023）特质跳跃分解框架，将特质方差分解为特质扩散方差（IDVAR）、正特质跳跃方差（IPJVAR）和负特质跳跃方差（INJVAR），发现IPJVAR与股票后续收益呈最强负相关。

## 构造方法

1. 使用[[ff3-mo-xing|FF3模型]]（或CAPM模型）剥离系统性收益，提取特质收益
2. 在过去60个交易日中，仅选取特质收益为正（上行）的交易日
3. 对这些上行日的特质收益计算波动率

## 理论基础

Lee（2023）发现正特质跳跃方差（IPJVAR）是未来偏度的重要预测因子，契合投资者对短期"异常大幅收益"的偏好。投资者对高IPJVAR的股票愿意支付更高溢价，导致这些股票后续收益更低。基于IPJVAR构建的多空策略夏普比率显著高于传统特质波动率策略。

## 核心表现（RESVOL60_JUP_FF3）

| 指标 | 数值 |
|------|------|
| RankIC | -9.08% |
| 年化ICIR | -3.81 |
| IC胜率 | 89.42% |
| 多头超额年化收益 | 7.63% |
| 多头夏普比率 | 1.67 |

相对原始RESVOL60_FF3因子，多头超额年化收益提升1.93个百分点，ICIR从-3.32提升至-3.81，是单一改进因子中效果最显著的。

## 与其他定价模型的比较

- 基于原始收益的VOL60_JUP：多头超额5.05%，ICIR -3.23
- 基于CAPM的RESVOL60_JUP_CAPM：多头超额6.64%，ICIR -3.62
- 基于FF3的RESVOL60_JUP_FF3：多头超额7.63%，ICIR -3.81（最优）