---
type: entity
title: networkx
created: 2025-07-20
updated: 2025-07-20
tags: [Python库, 网络分析, 量化工具]
related: [python-bian-cheng-yu-yan, sklearn, zi-chan-jian-wang-luo-xi-tong]
sources: ["[202507201423]中金固收基于网络系统的固收轮动网络构建与Python实践.md"]
---
# networkx

Python语言中最主流的复杂网络分析库，提供图（Graph）对象的创建、操作、分析功能。

## 在量化投资中的应用

[[中金固收]]2025年发布的[[资产间网络系统]]研究中，networkx是核心实现工具：

1. **网络构建**：通过`nx.Graph()`初始化空图，`G.add_node()`和`G.add_edge()`添加节点和带权边
2. **中心性计算**：
   - `nx.pagerank(G, weight='weight')`：计算[[PageRank中心性]]（累积影响力）
   - `nx.betweenness_centrality(G, weight='weight')`：计算[[Betweenness枢纽中心性]]（枢纽传导力）
   - `nx.closeness_centrality(G, distance='weight')`：计算[[Closeness距离中心性]]（重定价速度）

## 与其他工具的协同

在[[KNN网络构建]]流程中，networkx与[[sklearn]]协同工作——sklearn负责`StandardScaler`标准化和`NearestNeighbors`近邻计算，networkx负责图对象管理和中心性分析。