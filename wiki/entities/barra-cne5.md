---
type: entity
title: Barra CNE5
created: 2023-06-02
tags:
  - 风险模型
  - 因子体系
  - Barra
related:
  - uoidr-yin-zi
  - te-yi-xing-shou-yi-yu-te-yi-xing-feng-xian
  - zi-ben-li-de-tu-chu-liang-cgo-yin-zi
  - tian-ruan-ke-ji
sources: ["[202306021946", "[202409130737", "[202306021946]基于高频数据的风险不确定性因子因子选股系列之五.md", "[202409130737]广发金工2024精选深度报告系列之九资本利得突出量的多频率测算.md"]
updated: 2026-05-23
---

# Barra CNE5

MSCI Barra 发布的中国A股多因子风险模型（China Equity Model 5），是A股量化投资领域最广泛使用的风格因子体系与风险分析框架之一。

## 核心功能

- 提供系统化的风格因子和行业因子暴露分析
- 用于因子中性化处理，剥离风格暴露对因子收益的干扰
- 评估新因子与已有风格因子的相关性，验证增量信息

## 风格因子体系

Barra CNE5 通常包含以下大类风格因子：市值（Size）、Beta、动量（Momentum）、残差波动率（Residual Volatility）、非线性市值（Non-linear Size）、账面价值比（Book-to-Price）、流动性（Liquidity）、盈利（Earnings Yield）、投资（Investment）、杠杆（Leverage）等。

## 在本维基中的应用

### UOIDR 因子研究

[[uoidr-yin-zi|UOIDR因子]]与 Barra CNE5 风格因子的相关性检验结果表明：

- 与所有 Barra 风格因子相关性均较低
- 略微偏向市值（Size）、流动性（Liquidity）和特异性波动率（Idiosyncratic Volatility）
- 证明 UOIDR 因子提供了增量选股信息，无法被传统风格因子解释

### CGO 因子研究

广发金工在[[zi-ben-li-de-tu-chu-liang-cgo-yin-zi|CGO因子]]研究中，使用 Barra CNE5 风格因子作为参照基准进行相关性分析，验证 CGO 因子相对传统风格因子的增量信息。研究结论显示，CGO 因子与 Barra CNE5 风格因子的相关性总体较小，表明其提供了独立的选股信息。

#### CGO 相关性分析要点

- CGO 系列因子内部，回溯周期参数的影响相对更大
- 数据频率（日线 vs 分钟线）对因子间相关性的影响相对较小
- 与传统风格因子（市值、价值、动量等）的相关性较低，适合作为增量因子纳入多因子模型