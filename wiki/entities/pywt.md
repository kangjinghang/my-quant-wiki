---
type: entity
title: pywt（PyWavelets）
created: 2021-10-24
updated: 2021-10-24
tags: [Python库, 信号处理, 小波变换]
related: [li-san-xiao-bo-bian-huan, jiang-zao-chu-li, python-bian-cheng-yu-yan]
sources: ["[202110241426]中金固收可转债低噪声下的转债强化策略及Python实现.md"]
---
# pywt（PyWavelets）

Python开源小波变换库，全称PyWavelets。是[[中金固收]]在转债强化策略研究中实现[[离散小波变换|离散小波变换（DWT）]]的核心底层计算工具。

## 核心功能

- `pywt.dwt(data, wavelet)`：执行单层离散小波变换，返回近似系数（cA，趋势信号）和细节系数（cD，噪声信号）
- 支持多种小波基函数：haar、db、sym、coif等
- 本策略中选用`'haar'`基进行迭代滤波

## 在转债策略中的应用

中金固收使用`pywt.dwt`对转债正股价格序列进行5次迭代Haar变换：
- 每次变换数据量减半（128→64→32→16→8→4）
- 最终保留4个关键近似系数点
- 结合[[趋势形态分类]]进行正股趋势判断

该库的使用使得复杂的信号处理算法能够以极简的Python代码实现，是[[Python编程语言]]量化工具生态的重要组成部分。