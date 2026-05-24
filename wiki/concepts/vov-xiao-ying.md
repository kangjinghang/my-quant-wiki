---
type: concept
title: VOV效应
created: 2023-06-02
updated: 2023-06-02
tags: [波动率, 风险不确定性, 市场异象, 因子投资]
related: [uoidr-yin-zi, yi-shi-xian-bo-dong-lv, te-yi-xing-shou-yi-yu-te-yi-xing-feng-xian]
sources: ["[202306021946]基于高频数据的风险不确定性因子因子选股系列之五.md"]
---
# VOV效应

VOV（Volatility of Volatility）效应指**波动率的不确定性与股票未来收益在截面上呈显著负相关**的现象。这一效应表明：风险水平越稳定、可预测性越强的资产，其预期表现越好。

## 理论基础

VOV效应的学术基础来自Baltussen et al.（2018）的研究"Unknown Unknowns: Uncertainty About Risk and Stock Returns"。其核心逻辑包含两个层面：

1. **影响收益分布**：波动率是收益分布的重要参数。当波动率本身也是随机变量时，波动率的变动程度会通过影响波动率水平进而影响收益分布。
2. **影响投资决策**：波动率的不确定性会进入投资者的效用函数，对不同风险厌恶程度的投资者产生差异化影响。

## 与低风险异象的区别

VOV效应与传统的低风险异象（Low Risk Anomaly）机制不同：

- VOV因子与已实现波动率（RV）的截面相关性均值仅为0.22
- 已实现波动率因子收益主要来自空头，分层效果差
- VOV因子多头收益显著（年化超额15.81%），分层效果好
- VOV效应在高波动率环境下更强，除以窗口期均值可增强效应

## A股实证

[[dong-bei-zheng-quan-jin-gong-tuan-dui|东北金工团队]]在2018-2023年全A股数据上系统验证了VOV效应：

- 基于已实现波动率的VOV因子：Rank IC 5.26%，多空Sharpe 5.07
- 基于特异性收益的ID_VOV因子改进后：Rank IC 5.77%，多空Sharpe 5.37
- 最终合成的[[uoidr-yin-zi|UOIDR因子]]：Rank IC 6.32%，多空Sharpe 5.48

## 市场对标

在期权市场中，VIX指数反映隐含波动率（对未来风险的预期），而VVIX指数衡量VIX自身的波动（风险的不确定性）。学术研究表明VVIX具有独立于VIX的动态性，可捕捉更丰富的风险信息。