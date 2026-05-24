---
type: concept
title: FF3模型（Fama-French三因子模型）
created: 2025-09-07
updated: 2025-09-07
tags: [资产定价, 因子模型, 定价模型]
related: [te-zhi-bo-dong-lv-yi-xiang, xian-zhu-shang-xing-te-zhi-bo-dong-lv-yin-zi, xian-zhu-xin-xi-te-zhi-bo-dong-lv-yin-zi]
sources: ["[202509071457]特质波动率因子的重构.md"]
---
# FF3模型（Fama-French三因子模型）

## 定义

Fama-French三因子模型（1993）是经典的资产定价模型，在CAPM基础上增加规模因子（SMB）和价值因子（HML），用于解释股票收益的截面差异。

## 模型形式

$$r_i - r_f = \alpha_i + \beta_{i,M}(r_M - r_f) + \beta_{i,SMB} \cdot SMB + \beta_{i,HML} \cdot HML + \epsilon_i$$

其中 $\epsilon_i$ 为特质收益（idiosyncratic return），即剥离系统性收益后的残差。

## 在特质波动率研究中的应用

FF3模型是特质波动率因子构造的基准定价模型：

1. 用FF3模型回归股票收益，提取残差（特质收益）
2. 对特质收益计算波动率，得到特质波动率
3. 相比CAPM模型，FF3剥离了更多系统性风险，特质收益更"纯净"

东北金工研究表明，基于FF3的特质波动率因子表现优于基于CAPM的因子（如RESVOL60_JUP_FF3多头超额7.63% vs RESVOL60_JUP_CAPM的6.64%）。