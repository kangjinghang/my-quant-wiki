---
type: entity
title: fimage因子
created: 2025-01-14
updated: 2025-01-14
tags: [量化因子, CNN, 图像因子, 广发金工]
related: [guang-fa-zheng-quan-jin-gong-tuan-dui, juan-ji-shen-jing-wang-luo, level2-gao-pin-yin-zi, etf-lun-dong-ce-lue]
sources: ["[202501141252]广发金工基于Level2因子的ETF轮动策略.md"]
---
# fimage因子

## 定义

fimage因子是[[guang-fa-zheng-quan-jin-gong-tuan-dui|广发证券金融工程团队]]前期发布的基于[[juan-ji-shen-jing-wang-luo|卷积神经网络]]（CNN）的图像类选股因子。该因子将股票行情数据转化为图像形式，通过CNN模型提取特征并生成选股信号。

## 在ETF轮动中的应用

fimage因子同样被用于ETF轮动策略。在与[[level2-gao-pin-yin-zi|Level2高频因子]]的相关性分析中：

- fimage因子与"大小单"主题因子存在一定相关性
- fimage因子与长短单因子的相关性相对较低
- **总体而言，fimage因子与Level2因子相关性较低**

## 因子合成效果

由于fimage因子与Level2因子之间的低相关性，两者合成后能产生边际提升效果：
- Level2因子内部合成无效（因子间相关性过高）
- Level2因子与fimage因子合成后，多头组合回测年化收益边际提高

## 研究意义

fimage因子代表了将深度学习（CNN）应用于量化选股的一个方向。其与Level2订单流因子的低相关性表明，不同数据源和不同方法论构建的因子具有互补价值，为多因子组合提供了理论支撑。