---
type: concept
title: 板块相似度切换机制
created: 2025-07-20
updated: 2025-07-20
tags: [网络分析, 策略增强, 动态切换]
related: [zi-chan-jian-wang-luo-xi-tong, pagerank-zhong-xin-xing, betweenness-shu-niu-zhong-xin-xing, gu-shou-jia-lun-dong-ce-lue]
sources: ["[202507201423]中金固收基于网络系统的固收轮动网络构建与Python实践.md"]
---
# 板块相似度切换机制

以市场平均板块间相似度为阈值，动态切换[[PageRank中心性]]与[[Betweenness枢纽中心性]]两类因子的策略增强机制。

## 切换逻辑

| 市场状态 | 相似度变化 | 选择因子 | 经济学解释 |
|----------|-----------|----------|-----------|
| 主题离散、资金分散 | 相似度**降低** | PageRank | 高PageRank板块凭累积影响力率先聚拢资金，形成主线 |
| 资金趋同、风格切换 | 相似度**提升** | Betweenness | 高Betweenness枢纽板块成为风格切换中间节点，获取中继溢价 |

## 策略效果

动态切换策略2013年以来年化收益率12.97%，显著优于PageRank单体（10.37%）和Betweenness单体（9.25%），解决了单一因子适应性不足的问题。

## 开放问题

- 板块相似度切换指标的阈值如何确定？报告未明确披露阈值选取标准
- 是否做过参数敏感性分析？
- 切换频率和交易成本对实际收益的影响？