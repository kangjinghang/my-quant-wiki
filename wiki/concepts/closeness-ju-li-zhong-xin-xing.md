---
type: concept
title: Closeness距离中心性
created: 2025-07-20
updated: 2025-07-20
tags: [网络分析, 中心性, Closeness]
related: [zi-chan-jian-wang-luo-xi-tong, pagerank-zhong-xin-xing, betweenness-shu-niu-zhong-xin-xing]
sources: ["[202507201423]中金固收基于网络系统的固收轮动网络构建与Python实践.md"]
---
# Closeness距离中心性

衡量某一板块至网络中所有其他板块平均最短路径长度倒数的中心性指标，反映信息重定价速度。

## 经济学含义

Closeness数值越高，意味着该板块与其他所有板块的平均距离越近，在震荡环境中容易**率先完成重定价**，是整体行情的"**体温计**"。

当前（截至2025年7月15日）典型的高Closeness板块包括：有色金属、基础化工、汽车、机械设备等。

## 在策略中的角色

与[[PageRank中心性]]和[[Betweenness枢纽中心性]]不同，Closeness在本研究中主要作为辅助观测指标（行情"体温计"），而非直接的轮动选股因子。报告中的动态切换策略主要在PageRank与Betweenness之间切换。