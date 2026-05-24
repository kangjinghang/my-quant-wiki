---
type: concept
title: DFQ-2020因子风险模型
created: 2024-06-05
updated: 2024-06-05
tags: [风险模型, 因子模型, Barra, 东方证券]
related: [risk-attention-mo-xing, dong-fang-zheng-quan-jin-gong-tuan-dui]
sources: ["[202406050810]专题研究基于风险注意力的因子挖掘模型.md"]
---
# DFQ-2020因子风险模型

由[[dong-fang-zheng-quan-jin-gong-tuan-dui|东方证券金融工程团队]]自主研发的A股因子风险模型，类似于国际通用的Barra风险模型。该模型是[[risk-attention-mo-xing|Risk-Attention模型]]中构建注意力权重矩阵（Q和K）的核心数据来源。

## 模型结构

- **大类因子**：10个风险因子，取值为成分因子的算术平均
- **行业哑变量**：29个[[zhong-xin-yi-ji-hang-ye-zhi-shu|中信一级行业]]分类变量
- **总计**：39个截面风险因子
- **拟合能力**：对全市场的Adjusted R-square达21.4%

## 在Risk-Attention中的角色

DFQ-2020的10个大类风险因子经不同线性变换后分别生成Query和Key向量，其点积经Softmax归一化形成股票间的注意力权重矩阵。这使模型能够基于**风险特征的自适应关联**构建隐式图，而非依赖人为定义的显式关联关系。

## 与Barra模型的关系

DFQ-2020的设计理念与国际主流的Barra风险模型（如MSCI Barra USE4/CHS4）类似，通过多因子框架解释股票收益率的风险来源，但针对中国市场特征进行了本土化适配。