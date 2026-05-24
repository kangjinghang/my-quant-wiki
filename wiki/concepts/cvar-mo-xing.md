---
type: concept
title: CVaR模型（条件风险价值）
created: 2020-02-05
updated: 2020-02-05
tags: [风险管理, 尾部风险, VaR, CVaR]
related: [vcvar-yin-zi, di-bo-dong-yi-xiang]
sources: ["[202002051500]方正金工市场微观结构剖析系列之一分钟线的尾部特征.md"]
---
# CVaR模型（条件风险价值）

CVaR（Conditional Value at Risk，条件风险价值），又称Expected Shortfall，是超过VaR的损失的期望值，即最坏(1-α)%损失的平均值。相比VaR，CVaR能更稳健地度量极端尾部风险。

## 与VaR的关系

- **VaR**：在给定置信度α下，资产可能遭受的最大损失值。VaR无法估计超出最大损失之外的超额损失，在极端情况下可能低估实际风险
- **CVaR**：度量超过VaR值部分损失的平均情况，在相同置信度下CVaR值不小于VaR

## CVaR的优势

1. **更完整的尾部刻画**：VaR只度量置信度下的最大损失，CVaR覆盖所有极端尾部情景
2. **数值稳健**：当置信度小幅变化时，CVaR不会发生大幅跳跃（VaR函数非连续且非凸，可能对置信度变化非常敏感）
3. **更合理的经济解释**：被学术界和金融界认为是一种更为科学合理的现代风险管理技术

## 在量化投资中的应用

[[fang-zheng-jin-gong|方正金工]]将CVaR应用于日内分钟收益率序列的尾部风险度量：
- 使用左侧5% CVaR值刻画日内下行尾部风险
- 结合[[vwar-cheng-jiao-liang-jia-quan-ping-jun-shou-yi-lv|VWAR]]序列构建[[vcvar-yin-zi|VCVaR因子]]
- 每日计算CVaR值，月末取算术平均得到月频因子