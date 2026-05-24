---
type: concept
title: 赔率值
created: 2024-08-11
updated: 2024-08-11
tags: [交易信号, 赔率, 固收择时]
related: [yu-ce-wu-cha-fen-bu-xiu-zheng, gu-shou-jia-jiu-qi-qie-huan-ce-lue, hui-che-yue-shu]
sources: ["[202408111421]中金固收交易实现固收XGBoost与NS模型的碰撞.md"]
---
# 赔率值

赔率值是收益率潜在下行bps与潜在上行bps的比值，作为[[gu-shou-jia-jiu-qi-qie-huan-ce-lue|固收+久期切换策略]]的核心交易信号。

## 计算逻辑

1. 基于[[yu-ce-wu-cha-fen-bu-xiu-zheng|误差分布修正]]后的预测区间，计算各期限指数在设定准确度下的上行和下行空间
2. 上行bps：收益率预测区间上界对应的价差损失
3. 下行bps：收益率预测区间下界对应的价差收益
4. 赔率值 = 下行bps / 上行bps

## 交易规则

| 赔率值 | 操作 |
|--------|------|
| < 1 | 组合保留最短久期品种维持参与 |
| > 1 | 在回撤约束下选择赔率较高的长久期策略 |

## 与回撤约束的配合

赔率值仅提供方向信号，实际仓位调整需结合[[hui-che-yue-shu|回撤约束]]——计算收益率上行风险在月度窗口是否满足组合可允许回撤要求。
