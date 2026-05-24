---
type: entity
title: Qlib（微软量化投资平台）
created: 2023-05-12
updated: 2026-05-23
tags: [开源工具, 量化投资, 微软, 机器学习, 量化平台]
related: [gru-wang-luo, zhu-yi-li-ji-zhi, hua-tai-jin-gong, lightgbm, alpha-158-yin-zi-ji, fen-zhong-yin-zi-mo-xing]
sources: ["[202305120932", "[202509080930"]华泰金工神经网络多频率因子挖掘模型.md"]
---

# Qlib（微软量化投资平台）

## 简介

微软研究院开发的开源量化投资AI框架（Quantitative Investment Platform），GitHub地址：https://github.com/microsoft/qlib。提供从数据获取、因子构建、模型训练到回测分析的全流程工具链，是量化研究中广泛使用的基础平台。

## 主要特性

- 面向量化投资的AI导向设计
- 内置多种经典模型（XGBoost、LightGBM、LSTM、ALSTM、Transformer等）
- 支持自定义模型和数据处理流程
- 提供标准化的回测评估框架
- 默认提供[[alpha-158-yin-zi-ji|Alpha158]]与Alpha360因子集，作为量化研究中广泛使用的基础特征集

## Alpha158 与 Alpha360 因子集

- **Alpha360**：枚举法构建，基于六个基础特征（开盘价、最高价、最低价、收盘价、成交均价、成交量），回溯过去60个交易日
- **Alpha158**：借鉴经典量价因子构建思想，通过时间跨度参数d（短期[1-5]，中长期[5,10,20,30,60]）从动量、波动率、流动性等多维度刻画股价短中长期动态特征

中信建投团队的前期研究表明，Alpha158作为机器学习特征输入的预测效果优于Alpha360。

## 应用案例

### 在华泰金工神经网络多频率因子挖掘模型中的应用

[[hua-tai-jin-gong|华泰金工]]在《神经网络多频率因子挖掘模型》中参考了Qlib中ALSTM（Attention LSTM）模型的相关代码来实现带[[zhu-yi-li-ji-zhi|注意力机制]]的GRU网络。尽管最终测试中注意力机制未取得改进效果，但Qlib的实现为模型构建提供了基础参考。

### 在[[fen-zhong-yin-zi-mo-xing|分钟因子模型]]中的应用

- Alpha158因子集作为分钟频模型的初始特征来源之一
- LightGBM模型的默认超参数直接采用Qlib的预设配置，避免过拟合