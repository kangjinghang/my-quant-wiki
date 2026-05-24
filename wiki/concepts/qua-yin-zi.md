---
type: concept
title: QUA因子（分位数因子）
created: 2022-06-12
updated: 2022-06-12
tags: [高频因子, 选股因子, 单笔成交金额, 市场微观结构]
related: [mts-yin-zi, mte-yin-zi, sr-yin-zi, xiang-dui-da-dan-kuang-jia, gao-pin-shu-ju-di-pin-yin-zi, kai-yuan-zheng-quan-jin-gong-tuan-dui]
sources: ["[202206121335]高频因子单笔成交金额序列中的主力行为刻画开源金工.md"]
---
# QUA因子（分位数因子）

QUA因子（Quantile Factor）是基于分钟单笔成交金额归一化分位数构造的选股因子，核心捕捉"[[xiang-dui-da-dan-kuang-jia|相对大单]]"对股票的关注度。

## 构造方法

1. 取每个交易日全部分钟单笔成交金额数据
2. 将不同股票的单笔金额分布归一化映射到[0,1]区间，消除价格水平差异
3. 计算归一化后序列的分位数作为日内因子值
4. 取过去20日均值作为最终因子值
5. 回归20日均价取残差以进一步消除价格因素干扰

## 核心表现

| 指标 | 数值 |
|------|------|
| Rank IC | -0.072 |
| Rank ICIR | 3.57 |
| 多头年化收益 | 24.69% |
| 多头信息比率 | 3.59 |

## 选股逻辑

在[[xiang-dui-da-dan-kuang-jia|相对大单]]框架下，分钟单笔成交金额分布越集中、整体右偏程度越高，说明主力（"相对大单"）对该股票的关注度越高，未来股价表现越好。

## 数学拆解

QUA因子的核心部件是**A_90%/A_10%比值因子**：
- A_90%和A_10%分别为单笔成交金额分布的90%和10%分位值
- 比值因子年化ICIR为3.03
- QUA因子回归掉比值因子后，残差项（QUA-）多空IR仍有3.08
- 比值因子回归掉QUA因子后，残差项选股效果不显著
- 说明QUA因子包含比值因子以外的额外信息

## 与现有因子的关系

- 与[[cong-ming-qian-yin-zi|聪明钱因子]]、[[apm-yin-zi-mo-xing|APM因子]]、[[li-xiang-fan-zhuan-yin-zi|理想反转因子]]相关性较低
- 与Barra流动性因子相关系数低于0.45
- 剔除Barra风格因子后多头年化收益仍达20.3%