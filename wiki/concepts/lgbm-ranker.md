---
type: concept
title: LGBMRanker
created: 2023-10-17
updated: 2023-10-17
tags: [机器学习, LightGBM, 排序学习, 量化选股]
related: [pai-xu-xue-xi, lambda-mart, gun-dong-xun-lian, zi-jin-liu-xiang-shu-ju]
sources: ["[202310171517]专题报告基于价量数据的排序学习选股模型.md"]
---
# LGBMRanker

LGBMRanker是一种基于LightGBM的[[pai-xu-xue-xi|排序学习]]模型，专门用于排序任务。由Microsoft团队于2016年提出并开源的LightGBM框架中提供，本质上是[[lambda-mart|LambdaMART]]算法的高效工程实现。

## LightGBM框架特点

LightGBM（LGBM）是一种高效的梯度提升决策树（GBDT）算法，采用多项优化技术：
- **基于Histogram的决策树算法**：将连续特征离散化为直方图，加速分裂点搜索
- **基于梯度的单侧采样（GOSS）**：保留大梯度样本，随机采样小梯度样本，降低计算量
- **排他性特征捆绑**：将互斥特征合并为一个特征，减少特征维度

这些优化使LGBM在训练过程中具有高度并行性和低内存消耗，降低过拟合风险，提高泛化能力。

## LGBMRanker的特殊设计

LGBMRanker在LightGBM基础上进行了排序任务定制：
- 增加了排序相关的损失函数（基于[[lambda-mart|LambdaMART]]的lambda梯度）
- 支持排序评价指标（如NDCG）作为评估标准
- 以(query, documents)形式组织训练数据

## 在量化选股中的实证应用

[[hua-chuang-jin-gong|华创金工]]2023年研究报告使用LGBMRanker构建选股模型：

- **股票池**：[[hu-shen-300-zhi-shu|沪深300]]、[[zhong-zheng-500-zhi-shu|中证500]]、[[zhong-zheng-1000-zhi-shu|中证1000]]成份股共1800只
- **特征**：价量数据（资金流向）+ [[yi-zhi-yu-qi|一致预期]]，经9种算子变换
- **标签**：未来一个月涨跌幅分30组
- **训练**：[[gun-dong-xun-lian|滚动训练]]，12个月训练+3个月验证
- **选股**：每月取排序前50只股票构建组合
- **回测结果**：2015年11月至2023年8月，累计绝对收益167.31%，超额收益160.16%，年化收益13.28%