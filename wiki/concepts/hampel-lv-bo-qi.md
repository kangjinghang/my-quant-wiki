---
type: concept
title: Hampel滤波器
created: 2024-03-22
updated: 2024-03-22
tags: [数据预处理, 统计方法, 去极值]
related: [pmi-cai-gou-jing-li-ren-zhi-shu, shuang-yin-zi-ding-jia-mo-xing]
sources: ["[202403220743]华泰金工双因子模型PMI分析和预测.md"]
---
# Hampel滤波器

## 简介

Hampel Filter是一种基于中位数绝对偏差（MAD）的鲁棒去极值方法。在[[pmi-cai-gou-jing-li-ren-zhi-shu|PMI]]数据预处理中，[[hua-tai-jin-gong|华泰金工]]使用该方法处理疫情等极端事件引起的数据异常值。

## 在PMI分析中的应用

PMI数据大部分集中在40-60区间，但2008年金融危机和2020年4月（新冠疫情）存在两个极小值区域。2020年的极值显著偏离常规数据走势，通过Hampel Filter进行去极值处理以消除极端事件对PMI数据走势的影响。2008年附近数据因波及时间段较长、对数据结构影响较大，暂不进行处理。

## 局限性

- 对于"未来极值"的判断缺乏客观标准，实际投资中可能面临如何识别和处理新极端值的挑战
- 手动选择性地处理部分极端值（如处理2020年但不处理2008年）存在主观性