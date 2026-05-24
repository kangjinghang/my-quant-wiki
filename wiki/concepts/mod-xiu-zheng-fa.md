---
type: concept
title: MOD修正法
created: 2022-09-04
updated: 2022-09-04
tags: [方法论, 资金流, 截面回归, 开源金工]
related: [cnir-yin-zi, zi-jin-liu-dong-li-xue, zhu-dong-mai-mai-yin-zi, fan-zhuan-yin-zi-de-wei-guan-jie-gou]
sources: ["[202209042126]大小单重定标与资金流因子改进开源金工.md"]
---
# MOD修正法

MOD修正法（Momentum-Orthogonal Decomposition）是[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源证券金融工程团队]]于2022年提出的资金流数据修正方法，通过截面回归剥离资金流中与涨跌幅（反转因素）相关的成分，从而提纯资金流的Alpha信息。

## 核心逻辑

从[[zi-jin-liu-dong-li-xue|资金流动力学]]角度理解，大单资金流与涨跌幅呈正相关，其成因是主力资金买卖不平衡导致价格变动。这意味着原始资金流因子中混杂了反转效应的负向贡献，需要加以剥离。

## 修正步骤

以大单资金为例：

1. 统计每个交易日的大单买入成交金额B和大单卖出成交金额S
2. 计算[[imb-zhi-biao|IMB指标]]（买卖金额比代理变量）：IMB = log(B/S)
3. 逐个交易日进行截面回归：

   `log(IMB) = α + β · Ret + ε`

   其中Ret为当日涨跌幅，取残差项ε作为修正系数
4. 基于修正系数反算买入和卖出的比例关系，重新分配成交金额：

   - B' = (B + S) × exp(ε) / (1 + exp(ε))
   - S' = (B + S) / (1 + exp(ε))

## 效果提升

MOD修正法对资金流因子有显著提纯效果：

- NIR因子多空IR：2.63 → NIR_MOD因子多空IR：4.76（修正后）
- NI_MOD、NIPCT_MOD因子的多空IR均提升至3.5以上
- 因子分组单调性明显改善，多空收益回撤幅度显著降低

## 理论基础

MOD修正法的核心假设是：资金流中与涨跌幅相关的部分属于"信息优势驱动价格变动"的副产品，而非独立的信息信号。通过剥离这一成分，可以获取更纯净的资金流Alpha。

## 与其他方法的关联

- 与[[fan-zhuan-yin-zi-de-wei-guan-jie-gou|反转因子的微观结构]]研究一脉相承，本质上是在剥离反转效应
- 与[[w-shi-qie-ge|W式切割]]方法论同属[[yin-zi-qie-ge-lun|因子切割论]]框架——通过对因子内部结构的精细分解来提纯Alpha