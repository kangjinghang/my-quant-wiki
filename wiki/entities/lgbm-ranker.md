---
type: entity
title: LGBMRanker
created: 2023-06-30
updated: 2023-06-30
tags: [机器学习, 排序学习, LightGBM, 量化投资]
related: [pai-xu-xue-xi, hua-chuang-jin-gong, xing-ye-lun-dong]
sources: ["[202306301142]专题报告基于排序学习的行业轮动模型.md"]
---
# LGBMRanker

## 概述

LGBMRanker是一种基于[[pai-xu-xue-xi|排序学习]]（Learning to Rank）的机器学习模型，专门用于排序任务。它构建在LightGBM框架之上，由Microsoft团队开发的梯度提升决策树（GBDT）算法的扩展版本。

## 技术特点

- **底层框架**：LightGBM（2016年开源），采用基于Histogram的决策树算法、梯度单侧采样（GOSS）和排他性特征捆绑等优化技术
- **排序方法**：属于Listwise方法，直接对整个样本列表进行排序评估和全局优化
- **损失函数**：内置排序相关的损失函数和评估指标（如[[gui-yi-hua-zhe-sun-lei-ji-zeng-yi|NDCG]]）
- **相关性映射**：标签与相关性得分的关系为 2^x - 1

## 在量化投资中的应用

[[hua-chuang-jin-gong|华创金工]]于2023年首次将该模型应用于A股[[xing-ye-lun-dong|行业轮动]]策略：

- **标的池**：[[zhong-xin-yi-ji-hang-ye-zhi-shu|中信一级行业指数]]（剔除综合金融）
- **特征**：行业历史价量数据，经标准化及分位数处理，含超额价量指标
- **标签**：行业周涨跌幅分为6组，数字越大表现越好
- **训练方式**：[[gun-dong-xun-lian|滚动训练]]，54周训练+4周验证
- **优化目标**：NDCG@5均值最大化

## 回测表现

在2007-2023年的17年回测中，基于LGBMRanker的行业轮动策略实现年化绝对收益17.53%，超额年化9.81%，信息比率0.921。

## 与传统方法的对比

| 维度 | 传统回归模型 | LGBMRanker |
|------|-------------|------------|
| 优化目标 | 绝对值预测精度 | 相对排序质量 |
| 输出 | 连续预测值 | 排序分组/排名 |
| 适用场景 | 预测具体收益 | 筛选最优标的 |