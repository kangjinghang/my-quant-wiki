---
type: concept
title: Fama-French三因子归因（RBSA）
created: 2021-09-10
updated: 2021-09-10
tags: [业绩归因, 因子模型, Fama-French]
related: [brinson-ye-ji-gui-yin-mo-xing, zong-he-xuan-ji-yin-zi, sai-dao-xing-ji-jin-chi-cang-xuan-gu]
sources: ["[202109101509]华安金工如何借鉴赛道型基金持仓基于业绩归因视角量化基本面系列报告之四.md"]
---
# Fama-French三因子归因（RBSA）

## 定义

基于收益的风格分析方法（Return Based Style Analysis），以基金净值收益率序列对市场收益、市值因子收益和账面市值比因子收益进行回归，截距项即为剔除了三大风格因子影响后的Alpha收益。

## 模型形式

将基金过去240日净值的日收益率对以下三因子做回归：
- **市场收益**：[[zhong-zheng-800-zhi-shu|中证800]]日收益率
- **市值因子（SMB）**：市值分三组的多空日收益率
- **账面市值比因子（HML）**：市值中性化后账面市值比分三组的多空日收益率

截距项α即基金剔除Fama三因子后的超额收益。

## 在选基中的应用

[[hua-an-jin-gong|华安金工]]使用该模型的核心逻辑：剔除风格因子之后的超额收益（Alpha）的持续性更强，对基金未来业绩具有更显著的预测能力。相比原始业绩动量，FF三因子Alpha更能反映基金经理真实的选股能力。

与[[brinson-ye-ji-gui-yin-mo-xing|Brinson业绩归因模型]]（PBSA，基于持仓）互补：RBSA基于净值序列，PBSA基于持仓数据，两者从不同角度评估基金能力。

## 与现有归因方法的关系

维基已收录的[[cl-gui-yin-mo-xing|CL模型（Chang-Lewellen归因）]]同为基于净值的归因方法，但CL模型将市场收益拆分为上涨和下跌两种状态以分离择时与择券能力。Fama-French三因子归因则侧重分离风格暴露后的纯Alpha。
