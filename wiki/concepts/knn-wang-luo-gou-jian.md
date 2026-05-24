---
type: concept
title: KNN网络构建
created: 2025-07-20
updated: 2025-07-20
tags: [网络分析, KNN, 机器学习, 资产网络]
related: [zi-chan-jian-wang-luo-xi-tong, gao-si-he-quan-zhong-ying-she, sklearn, networkx]
sources: ["[202507201423]中金固收基于网络系统的固收轮动网络构建与Python实践.md"]
---
# KNN网络构建

基于K近邻算法（K-Nearest Neighbors）构建资产间网络的核心算法步骤。通过计算每个资产与其他所有资产之间的欧氏距离，选取距离最近的K个对象作为邻域，形成稀疏的资产关联网络。

## 算法流程

1. **特征标准化**：使用`StandardScaler`消除量纲差异，避免数值大的特征主导距离
2. **距离计算**：使用`NearestNeighbors`计算欧氏距离，找出每个资产的K+1个最近邻（含自身）
3. **权重映射**：通过[[高斯核权重映射]]将欧氏距离转换为[0,1]相似度权重
4. **图构建**：使用[[networkx]]的`nx.Graph()`构建稀疏加权图

## 关键参数

| 参数 | 默认值 | 含义 |
|------|--------|------|
| K | 10 | 近邻个数，控制网络稀疏度 |
| τ | 0.3 | 高斯核带宽，控制权重衰减速度 |

## Python核心代码

```python
def buildGraph(features_df, k=10, tau=0.3):
    scaler = StandardScaler()
    X = scaler.fit_transform(features_df.values)
    nbrs = NearestNeighbors(n_neighbors=k + 1, metric='euclidean')
    nbrs.fit(X)
    distances, indices = nbrs.kneighbors(X)
    G = nx.Graph()
    # 逐节点添加边，高斯核权重
    ...
```

## 设计考量

- 仅对特征值进行归一化后直接计算欧氏距离，**未做赋权处理**——意味着价格、估值、流动性、市值、基本面各维度权重相同
- 选择KNN而非全连接图，是因为KNN生成的稀疏图更具可解释性，且避免全连接图的信息冗余