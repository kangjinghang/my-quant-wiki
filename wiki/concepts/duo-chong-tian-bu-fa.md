---
type: concept
title: 多重填补法
created: 2020-11-04
updated: 2020-11-04
tags: [数据清洗, 空值处理, Barra, 因子工程]
related: [barra-cne5-mo-xing, yi-chang-zhi-chu-li-eue3-vs-use4, yin-zi-zhong-xing-hua]
sources: ["[202011040800]有关Barra中国权益CNE5模型的思考上.md"]
---
# 多重填补法

Barra模型中处理[[yin-zi-bao-lu-du-yu-shou-yi-lv|因子暴露度]]缺失值的推荐方法，全称为Multiple Imputation。

## 数据缺失的两种模式

1. **随机缺失**：缺失无规律，可用样本均值或中位数简单填充。
2. **非随机缺失**：缺失本身具有特征偏好（如某些行业的公司更可能不披露特定财务数据），均值/中位数填充会导致估计有偏。

## 核心逻辑

通过股票其他特征的交叉验证来估计最可能的缺失值——具有一定相似度的股票（如同行业或相近市值）具有相似的因子暴露度的可能性较大。

## 具体算法

1. 对缺失某个因子暴露度的股票，以其非空的其他因子暴露度为解释变量。
2. 利用全样本中非空因子暴露度对该组因子进行回归，获得参数估计。
3. 用回归参数预测缺失值。

该方法本质上利用了因子之间的横截面相关性来推断缺失信息，避免了简单均值填充带来的分布扭曲和估计偏差。

## 与Barra官方文档的对应

Barra在USE4文档中的"data-replacement algorithm"描述较为模糊，[[zhong-yin-liang-hua-tuan-dui|中银量化团队]]将其解读并实现为多重填补法。