---
type: concept
title: "PIN模型族演进：从PIN到DPIN"
created: 2022-07-05
updated: 2022-07-05
tags: [PIN, VPIN, VWPIN, DPIN, 信息不对称, 模型演进]
related: [zhi-qing-jiao-yi-gai-lv-pin, dpin-yin-zi, fan-zhuan-jiao-yi-yu-yang-qun-jiao-yi]
sources: ["[202207050933]广发金融工程日内价量数据因子化研究高频数据因子研究系列八.md"]
---
# PIN模型族演进：从PIN到DPIN

## 概述

知情交易概率（Probability of Informed Trading）的度量经历了从间接到直接、从参数到非参数、从低频到高频的完整演进过程。这一模型家族的发展是市场微观结构理论在量化投资中的重要应用。

## 演进脉络

### 第一阶段：间接度量（早期研究）

使用买卖价差、换手率、股票价格方差等间接指标作为信息不对称的替代变量。这些变量虽与信息不对称存在因果关系，但刻画知情交易导致投资风险的准确性有限。

### 第二阶段：PIN模型（Easley等，1996）

- **全称：** Probability of Informed Trading
- **方法：** 基于买卖订单流构建混合泊松分布模型，利用极大似然估计（MLE）计算知情交易者占比
- **基础：** 序贯交易模型（Sequential Trade Model, Easley等, 1987）
- **局限：** 极大似然估计计算复杂，数值优化过程耗时长

详见：[[zhi-qing-jiao-yi-gai-lv-pin|知情交易概率（PIN）]]

### 第三阶段：VPIN模型（Easley等，2012）

- **全称：** Volume Synchronized PIN
- **核心改进：** 采用非参数估计方法，规避PIN模型MLE计算复杂的问题
- **逻辑：** 基于同等交易量时间区间内的买卖订单交易量不平衡性测度知情交易概率
- **优势：** 可实时更新，适合高频交易环境
- **局限：** 实证研究中曾出现度量失效现象

### 第四阶段：VWPIN模型（李平等，2020）

- **全称：** Volume-Weighted Probability of Informed Trading
- **核心改进：** 继承VPIN的买卖不平衡逻辑，同时将订单数量不平衡性纳入模型
- **方法：** 结合物理时间和交易量加权
- **目的：** 修正VPIN在实证中的度量失效问题

### 第五阶段：DPIN模型（Chang等，2014）

- **全称：** Dynamic Intraday Probability of Informed Trading
- **理论基础：** 扩展Campbell(1993)交易模型和Avramov(2006)自相关回归模型
- **核心创新：** 同时考虑知情买入与知情卖出交易，利用日内高频量价数据直接度量
- **行为逻辑：** 基于[[fan-zhuan-jiao-yi-yu-yang-qun-jiao-yi|反转交易与羊群交易]]的行为区分
- **应用：** 适用于个股选股，详见[[dpin-yin-zi|DPIN因子]]

## 各模型对比

| 模型 | 年份 | 方法 | 数据频率 | 计算复杂度 | 选股适用性 |
|------|------|------|---------|-----------|-----------|
| PIN | 1996 | 参数（MLE） | 日频 | 高 | 有限 |
| VPIN | 2012 | 非参数 | 高频 | 中 | 一般 |
| VWPIN | 2020 | 半参数 | 高频 | 中 | 一般 |
| DPIN | 2014 | 直接度量 | 5分钟 | 低 | 强 |

## 在量化投资中的意义

PIN模型族的演进为[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频因子]]研究提供了坚实的理论支撑。从依赖复杂参数估计到直接利用高频价量数据度量，DPIN模型使得知情交易概率这一学术概念真正转化为可用的选股因子，在A股市场展现出显著的Alpha捕获能力（IC均值0.044-0.061，多空年化收益37%-44%）。