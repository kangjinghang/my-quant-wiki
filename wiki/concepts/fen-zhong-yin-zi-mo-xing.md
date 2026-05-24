---
type: concept
title: 分钟因子模型
created: 2025-09-08
updated: 2025-09-08
tags: [分钟频率, 机器学习, 端到端, 因子模型]
related: [ge-ye-jiao-yi-ce-lve, ji-cheng-xue-xi-kuang-jia, gao-pin-shu-ju-di-pin-yin-zi, ri-nei-gu-jie-xing-tai-te-zheng, apm-yin-zi-mo-xing]
sources: ["[202509080930]逐鹿Alpha专题报告二十八分钟因子模型.md"]
---
# 分钟因子模型

分钟因子模型是一种直接在分钟频率上构建预测因子的端到端机器学习框架，区别于传统的"高频数据→降频至日频→选股"范式。该模型由[[zhong-xin-jian-tou-jin-gong-ji-ji-jin-yan-jiu-tuan-dui|中信建投金工团队]]在"逐鹿"Alpha专题报告（二十八）中提出。

## 核心理念

传统[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频因子]]范式将分钟级数据降频至日线级别进行Alpha因子挖掘。分钟因子模型则直接在分钟频率上进行端到端预测，保留更多原始信息，实现更精准的择时与选股结合。

## 方法论框架

1. **特征工程**：整合Factor Zoo分钟频因子与[[alpha-158-yin-zi-ji|Alpha158]]因子，通过LightGBM特征重要性筛选Top 20因子
2. **模型架构**：采用[[ji-cheng-xue-xi-kuang-jia|集成学习框架]]，融合LightGBM（截面非线性）与[[pegformer-mo-xing|pegformer]]（时序依赖）
3. **预测目标**：未来60分钟收益率
4. **交易执行**：14:40生成预测信号，指导[[ge-ye-jiao-yi-ce-lve|隔夜交易策略]]

## 关键成果

样本外（2022–2025.7）表现：
- IC均值0.087，IR达9.136
- 年化超额收益64.15%，夏普3.53（双边千二手续费）
- 因子分组单调性好，多空收益均衡

## 与现有研究的关系

- **vs [[apm-yin-zi-mo-xing|APM因子模型]]**：APM关注上午/下午收益差异的截面因子，分钟因子模型直接在分钟频率端到端建模
- **vs [[cong-ming-qian-yin-zi|聪明钱因子]]**：同为高频数据研究，但分钟因子模型不降频，直接在原始频率上预测
- **是[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频因子]]范式的进阶版本**

## 核心风险

- 年化换手率250倍，交易成本敏感性极高（千二→千三，收益从64%降至24%）
- IR>9的极端水平可能受分钟频计算方式放大
- 未讨论滑点与冲击成本
- 未提供与简单基准（如等权隔夜持有）的直接对比