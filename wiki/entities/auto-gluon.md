---
type: entity
title: AutoGluon
created: 2022-08-09
updated: 2022-08-09
tags: [自动机器学习, AutoML, 工具, 开源]
related: [jian-du-xue-xi-jian-mo-liu-cheng, dong-bei-zheng-quan-jin-rong-gong-cheng-tuan-dui]
sources: ["[202208091706]机器学习发展历程与量化投资的展望机器学习系列之一.md"]
---
# AutoGluon

## 基本信息

一种自动机器学习（AutoML）工具，由Erickson等人于2020年开发（arXiv:2003.06505）。AutoGluon通过模型集成同时训练多个简单的机器学习模型，再融合各个模型的结果达到较好的预测效果，无需手动调参。

## 在量化研究中的应用

[[dong-bei-zheng-quan-jin-rong-gong-cheng-tuan-dui|东北金工]]在报告中推荐将AutoGluon作为试验性建模工具，在正式模型选择之前对数据关系进行整体把握：

- 便捷性和不错的性能使其适合作为初始试验模型
- 不需要手动调参
- 通过多模型集成提升预测效果

## 参考文献

Erickson, N. et al. "AutoGluon-Tabular: Robust and Accurate AutoML for Structured Data." arXiv preprint arXiv:2003.06505, 2020.