---
type: concept
title: Barra与Fama因子模型比较
created: 2020-11-04
updated: 2020-11-04
tags: [因子模型, Barra, Fama, 方法论比较]
related: [barra-cne5-mo-xing, yin-zi-bao-lu-du-yu-shou-yi-lv, chun-yin-zi-zu-he]
sources: ["[202011040800]有关Barra中国权益CNE5模型的思考上.md"]
---
# Barra与Fama因子模型比较

Fama三因子模型与Barra多因子模型是学术界和行业内最知名的两个多因子模型体系，两者在因子收益率的计算逻辑上存在本质区别。

## Fama三因子模型

Fama模型是CAPM单市场因子模型的拓展，认为超额回报率由三个因子解释：
- **市场资产组合**（$R_m - R_f$）
- **市值因子**（SMB，Small Minus Big）
- **账面市值比因子**（HML，High Minus Low）

Fama的因子收益率为**真实多空组合收益率**。以SMB和HML为例，需要先按流通市值和BM数据将股票分2×3共6组（SL/SM/SH/BL/BM/BH），再通过市值加权计算多空收益率。

## 本质区别

| 维度 | Barra模型 | Fama模型 |
|------|-----------|----------|
| 因子收益率性质 | 截面回归的"预期收益率"（回归系数） | 真实多空组合的收益率 |
| 标准化处理 | Z-Score标准化，构建中性暴露度 | 分组排序，构建真实多空组合 |
| 模型定位 | 商业风险模型 | 学术资产定价模型 |

## 内在联系

若假设Fama选取了与Barra相同的因子种类，则：
- 两个模型对应的因子收益率数值不同（真实值 vs 预期值）。
- **Fama真实因子收益率的期望值应等于Barra回归估计的因子收益率**。

这一等价关系揭示了两种方法论在数学本质上的统一性：Barra的截面回归系数是Fama真实组合收益率的最佳线性无偏估计。