---
type: concept
title: 归一化折损累计增益（NDCG）
created: 2023-06-30
updated: 2023-06-30
tags: [评价指标, 排序学习, 信息检索]
related: [pai-xu-xue-xi, lgbm-ranker]
sources: ["[202306301142]专题报告基于排序学习的行业轮动模型.md"]
---
# 归一化折损累计增益（NDCG）

## 定义

归一化折损累计增益（Normalized Discounted Cumulative Gain, NDCG）是[[pai-xu-xue-xi|排序学习]]领域最常用的评价指标之一，用于衡量排序模型对项目排序的质量。值域为[0,1]，1表示完美排序。

## 计算层级

### 累计增益（CG）
将排序列表中每个文档的相关性得分简单累加，不考虑位置因素。

$$CG@K = \sum_{i=1}^{K} rel_i$$

局限：交换任意两个位置的相关性得分不影响CG值，无法反映排序准确度。

### 折损累计增益（DCG）
在CG基础上引入位置折损因子，排名越靠前的文档权重越大。

$$DCG@K = \sum_{i=1}^{K} \frac{2^{rel_i} - 1}{\log_2(i+1)}$$

### 归一化折损累计增益（NDCG）
将DCG除以理想排序下的DCG（IDCG），归一化到[0,1]区间：

$$NDCG@K = \frac{DCG@K}{IDCG@K}$$

## 优势

- **位置敏感性**：高相关性项目排在前面获得更高权重
- **跨列表可比**：对列表长度不敏感，可在不同长度的排序结果间公平比较
- **实用性**：常用NDCG@K形式（如NDCG@5），只关注前K个排序结果的质量

## 在量化投资中的应用

在[[hua-chuang-jin-gong|华创金工]]的[[lgbm-ranker|LGBMRanker]][[xing-ye-lun-dong|行业轮动]]模型中：

- **训练阶段**：NDCG@5作为[[gun-dong-xun-lian|滚动训练]]中超参数优化的评价标准
- **验证阶段**：以4周验证集的NDCG@5均值选择最优超参数
- **实践意义**：NDCG@5关注模型对排名前5行业的排序质量，与策略"每周推荐5个行业"的目标一致