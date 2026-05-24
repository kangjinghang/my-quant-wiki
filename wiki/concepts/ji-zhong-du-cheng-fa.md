---
type: concept
title: 集中度惩罚（HHI调整）
created: 2025-08-13
updated: 2025-08-13
tags: [因子优化, 集中度, HHI, 稳健性]
related: [score-report-llm-yin-zi, llm-yan-bao-qing-xu-jie-gou-hua-fen-xi]
sources: ["[202508131549]华安金工让情绪有结构大模型如何挖掘研报新价值量化研究系列报告之二十三.md"]
---
# 集中度惩罚（HHI调整）

基于赫芬达尔指数（HHI）的研报评分调整机制，对信息集中于单一类别的报告进行降分处理，鼓励多维度利好。是[[score-report-llm-yin-zi|score_report_llm]]因子构建中的稳健性增强措施。

## 设计动机

- 类别数量不仅代表信息广度，也体现"风险分散"效应
- 信息高度集中于单一利好的报告，一旦该利好退坡，业绩可能出现剧烈波动
- 覆盖多个利好类别的报告意味着企业在多维度均表现积极，具备更强的稳健性

## 计算方法

$$score\_mean\_hhi = score\_mean \times (1 - HHI)$$

其中HHI通过衡量摘要中各类别的篇幅占比（cat_lenₖ）计算集中度：

$$HHI = \sum_{k=1}^{K} (cat\_len_k)^2$$

HHI越高表示信息越集中，得分将被更多惩罚。

## 应用变体

1. **均值HHI调整（score_mean_hhi）** — 在均值基础上加入HHI调整
2. **篇幅加权HHI调整（score_by_len_hhi）** — 在篇幅加权基础上加入HHI调整
3. **篇幅&类别加权HHI调整** — 在双重加权基础上加入HHI调整

## 实证效果

- 加入HHI调整后，回归系数更大、P值更小，预测力更强（短期和中期）
- 在[[lei-bie-zhong-yao-xing-jia-quan|类别重要性加权]]体系中，HHI调整的边际影响较小，因为该算法本身已考虑类别数量因素
- 主要体现为稳健性调整而非预测力大幅提升

## 幂函数平滑调整（α调整）

作为HHI的替代方案，通过幂函数压缩篇幅占比的影响力，防止"篇幅主导效应"：

$$cat\_len\_adjusted_k = (cat\_len_k)^{\alpha}$$

即使某类别篇幅占比较高，其影响力也不会线性上升，同时中等篇幅类别也能获得合理权重。
