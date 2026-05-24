---
type: concept
title: 文本PEAD选股策略
created: 2023-02-13
updated: 2023-02-13
tags: [文本分析, PEAD, XGBoost, 盈余惯性]
related: [fen-xi-shi-yan-bao-wen-ben-yin-zi, xgboost-mo-xing, ying-yu-guan-xing-xian-xiang, huatai-jin-gong]
sources: ["[202302130900]华泰金工利用文本和反转改进机构调研选股.md"]
---
# 文本PEAD选股策略

## 定义

文本PEAD（Post-Earnings-Announcement Drift）选股策略是[[huatai-jin-gong|华泰金工]]提出的研究框架，利用分析师研报文本（标题和摘要）的词频特征，通过机器学习模型预测未来超额收益。

## 理论基础

PEAD（盈余惯性/盈余公告后漂移）是经典市场异象，即业绩公告后超预期股票持续跑赢低于预期股票的现象（详见[[ying-yu-guan-xing-xian-xiang|盈余惯性现象]]）。文本PEAD将这一概念扩展至文本域——分析师在研报中传达的信息尚未被市场充分定价，可通过文本学习方法提前捕获。

## 方法论

与[[fen-xi-shi-yan-bao-wen-ben-yin-zi|分析师研报文本因子]]构建方法一致：
1. 研报标题和摘要的词频矩阵作为特征
2. 未来超额收益的方向作为标签
3. [[xgboost-mo-xing|XGBoost]]滚动训练预测

## 关联报告

- 《文本PEAD选股策略》（2022.1.7）：框架首次提出
- 《基于BERT的分析师研报情感因子》（2021.1.8）：早期探索
- 《利用文本和反转改进机构调研选股》（2023.2.9）：将框架应用于机构调研场景