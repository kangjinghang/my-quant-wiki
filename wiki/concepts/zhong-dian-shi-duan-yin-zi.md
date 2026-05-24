---
type: concept
title: 重点时段因子（KeyPeriod）
created: 2025-12-05
updated: 2025-12-05
tags: [因子, 选股因子, Level2数据, 高频因子, 广发金工]
related: [zhu-bi-ding-dan-shu-ju, level2-hang-qing-shu-ju, gao-pin-shu-ju-di-pin-yin-zi, cong-ming-qian-yin-zi, apm-yin-zi-mo-xing, yin-zi-qie-ge-lun]
sources: ["[202512051506]广发金工用逐笔订单数据改进分钟频因子海量Level2数据因子挖掘系列六.md"]
---
# 重点时段因子（KeyPeriod）

## 定义

重点时段因子（KeyPeriod）是[[guang-fa-jin-gong|广发金工]]提出的选股因子族，核心方法论为：按涨跌幅、价格、成交金额、量价协同等指标对日内每个分钟进行分类，筛选出特定时段后统计该时段内的Level 2逐笔订单量价特征，从而构建月度选股因子。

## 构建逻辑

KeyPeriod因子的构建遵循"先筛选时段、后统计特征"的两步法：

1. **时段筛选**：按照涨跌幅、价格、成交金额、量价协同度等维度，将日内240个分钟分为"重点时段"和"普通时段"
2. **特征统计**：在筛选出的重点时段内，利用[[zhu-bi-ding-dan-shu-ju|逐笔订单数据]]统计量价特征（如大单占比、主买主卖比例等），形成因子值

## 四大因子类别

### 涨跌类因子 KeyPeriod_ret（33个）
按分钟涨跌幅筛选特定时段（横盘/下跌/上涨等），统计该时段内逐笔订单特征。
- 代表因子：**KeyPeriod_ret_zero**（横盘时段），RankIC均值-5.36%，胜率85.1%
- 代表因子：**KeyPeriod_ret_low5pct**（下跌时段），RankIC均值5.47%，胜率84.1%

### 价格类因子 KeyPeriod_price（30个）
按分钟价格水平筛选特定时段，统计该时段逐笔特征。
- 代表因子：**KeyPeriod_price_low5pct**（低价时段），RankIC均值5.59%，胜率85.3%

### 成交金额类因子 KeyPeriod_amount（30个）
按分钟成交金额筛选特定时段（大金额/小金额等），统计该时段逐笔特征。**该类因子表现最强。**
- 代表因子：**KeyPeriod_amount_top30pct**（大金额时段），RankIC均值**11.23%**，胜率84.8%
- 代表因子：**KeyPeriod_amount_low50pct**（小金额时段），RankIC均值**-10.50%**，胜率75.0%

### 量价协同类因子 KeyPeriod_sync（30个）
按分钟量价同步/背离程度筛选特定时段，统计该时段逐笔特征。
- 代表因子：**KeyPeriod_sync_low50pct**（量价背离时段），RankIC均值6.00%，胜率81.5%

## 因子独立性

经与Barra风格因子、深度学习因子及同类因子相关性检验：
- 4个因子（ret_zero、ret_low5pct、price_low5pct、sync_low50pct）与其他因子相关性基本在10%以内，**独立性良好**
- 2个成交金额类因子相关性较高，但整体控制在50%以内

## 方法论意义

KeyPeriod因子是[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频因子]]研究范式的重要扩展，从分钟频数据升级到逐笔订单数据。其"按阈值划分重点时段"的逻辑与[[yin-zi-qie-ge-lun|因子切割论]]思想一脉相承，均通过条件切分揭示交易的精细结构。与[[cong-ming-qian-yin-zi|聪明钱因子]]和[[apm-yin-zi-mo-xing|APM因子模型]]相比，KeyPeriod因子在数据颗粒度和时段划分维度上更为系统化。

## 局限性

1. **多重检验风险**：从123个因子中挑选6个展示，存在数据窥探风险
2. **因子衰减**：逐笔订单类因子一旦被广泛使用，Alpha可能快速衰减
3. **数据壁垒**：Level 2逐笔订单数据成本高、数据量大，普通投资者难以复制