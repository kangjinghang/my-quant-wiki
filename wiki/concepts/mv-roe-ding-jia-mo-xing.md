---
type: concept
title: M/V-ROE定价模型
created: 2023-12-20
updated: 2023-12-20
tags: [估值模型, ROE, 定价模型, PB-ROE]
related: [mv-yin-zi, val-yin-zi, pb-yin-zi-san-yuan-fen-jie-kuang-jia, jarrod-wilcox]
sources: ["[202312201517]华安金工PB之变精细分拆新生华彩量化研究系列报告之十三.md"]
---
# M/V-ROE定价模型

## 定义

将[[jarrod-wilcox|Jarrod Wilcox]]提出的经典PB-ROE定价模型应用于新构建的[[mv-yin-zi|M/V因子]]，将ln(M/V)与ROE通过行业分域回归取残差，或以rank形式简单结合，构建"估值+盈利"的复合因子。

## 理论基础

经典PB-ROE模型：ln(P/B) = ROE × T - k × T

其中T为投资周期，k为期望投资回报率。残差代表个股被高估或低估的程度。华安金工将其扩展为：

ln(M/V) 与 ROE 的行业分域回归 → M/V_ROE残差因子

## 核心发现

### 1. 行业分域的必要性
全市场回归R²低于2%，系数不显著。通过[[zhong-xin-yi-ji-hang-ye-zhi-shu|中信一级行业]]分域后模型才有意义。PE分域可进一步提升R²但效果有限。

### 2. ln转换 vs ROE贡献
- **对PB-ROE模型**：ln转换是驱动因子表现提升的主要原因，ROE贡献不如预期
- **对M/V-ROE模型**：ln转换和ROE共同推动提升，ROE显著改善稳定性
- 这一发现挑战了业界对PB-ROE模型中ROE核心作用的传统认知

### 3. 简单rank结合优于回归残差法

| 方法 | M/V_ROE_rank | M/V_ROE残差 |
|------|-------------|-------------|
| Rank IC | -6.4% | - |
| ICIR | **-3.34** | - |
| IC胜率 | 84.7% | — |
| 多头年化超额 | 11.3% | — |
| 年度胜率 | 100% | — |

M/V_ROE_rank全面超越PB_ROE_rank。

### 4. VAL+ROE增量有限
- [[val-yin-zi|VAL因子]]本身已足够强
- ROE近年失效形成拖累
- 引入ROE主要提升空头端表现（多空夏普从2.1升至3.2），但多头牺牲1%年化收益
- 建议尝试将VAL与其他更稳定的盈利因子组合

## 方法论启示

1. 复杂的回归残差模型不一定优于简单的rank加权
2. 在因子本身表现已经优秀时，叠加新因子可能带来边际递减甚至负面影响
3. 需关注辅助因子的时效性（ROE近年失效是VAL+ROE组合不如预期的主因）