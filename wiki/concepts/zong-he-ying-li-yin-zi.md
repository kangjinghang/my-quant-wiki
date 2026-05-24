---
type: concept
title: 综合盈利因子
created: 2025-11-21
updated: 2025-11-21
tags: [盈利因子, 因子融合, PB-ROE, 基本面量化]
related: [pb-roe-kuang-jia, roe-wen-ding-xing-yin-zi, roic, ronoa, fcffic, zong-he-gu-zhi-yin-zi]
sources: ["[202511211714]企业盈利能力评价指标的演进与优化基本面量化系列研究之四.md"]
---
# 综合盈利因子

综合盈利因子是[[zhao-shang-ding-liang-ren-tong-tuan-dui|招商定量任瞳团队]]通过多因子融合构建的复合盈利指标，是[[pb-roe-kuang-jia|PB-ROE策略2.0]]盈利端的核心产出。

## 构建逻辑

综合盈利因子由四个子因子经**分层等权**方法融合而成：

1. **线性剥离杠杆后稳定的ROE** — 剔除杠杆影响 + 融合[[roe-wen-ding-xing-yin-zi|稳定性因子]]
2. **稳定的[[roic|ROIC]]** — 修正口径匹配 + 融合稳定性因子
3. **稳定的[[ronoa|RONOA]]** — 剔除非核心经营 + 融合稳定性因子
4. **[[fcffic|FCFFIC]]** — 现金流替代利润，削弱[[ying-yu-guan-li-wen-ti|盈余管理]]，无需融合稳定性因子

## 分层等权融合方法

鉴于基于利润表的三个指标之间相关性较高（RONOA与ROE相关系数0.76），而[[fcffic|FCFFIC]]与利润表指标相关性均较低，采用两步融合：

1. **第一步**：线性去杠杆稳定ROE + 稳定ROIC + 稳定RONOA → 三因子等权汇总
2. **第二步**：汇总结果 + FCFFIC → 再次等权融合

这种方法避免了高相关性因子的简单等权偏差。

## 因子表现

| 口径 | Rank IC均值 | Rank ICIR | 年化多空收益 |
|------|-----------|----------|------------|
| 单季度 | 3.25% | 2.28 | 9.96% |
| TTM | 3.42% | 2.10 | 7.85% |

综合盈利因子在十档分组超额收益中呈现强单调性，Rank IC累计曲线也较原始ROE更为平稳。

## 演进路径

ROE →（去杠杆）→ ROA →（口径匹配）→ [[roic|ROIC]] →（剔除非核心）→ [[ronoa|RONOA]] +（现金流替代）→ [[fcffic|FCFFIC]] → 分层融合 → **综合盈利因子**

每一步改进均有明确的经济学逻辑和实证支持，构成完整的盈利因子改进体系。