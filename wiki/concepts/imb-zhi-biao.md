---
type: concept
title: IMB指标
created: 2022-09-04
updated: 2022-09-04
tags: [量化指标, 资金流, 买卖不平衡, 开源金工]
related: [mod-xiu-zheng-fa, zi-jin-liu-dong-li-xue, cnir-yin-zi]
sources: ["[202209042126]大小单重定标与资金流因子改进开源金工.md"]
---
# IMB指标

IMB指标（Imbalance Indicator）是衡量主力资金买卖不平衡程度的核心代理变量，定义为买入金额与卖出金额之比的对数：

**IMB = log(B / S)**

其中B为大单（或小单）买入成交金额，S为对应的卖出成交金额。

## 功能与用途

IMB指标在[[mod-xiu-zheng-fa|MOD修正法]]中扮演核心角色——作为截面回归的因变量，通过回归方程 `log(IMB) = α + β·Ret + ε` 剥离涨跌幅的影响，取残差项ε作为修正系数。

## 统计特征

- 大单IMB与涨跌幅呈显著正相关，体现了[[zi-jin-liu-dong-li-xue|资金流动力学]]中主力资金推动价格的逻辑
- 小单IMB与涨跌幅呈负相关，成因部分来自小单承受了大单的交易压力
- 大单IMB与涨跌幅的正相关在较短的统计周期和较低的划分阈值下最为显著