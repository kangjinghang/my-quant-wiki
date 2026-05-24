---
type: concept
title: 因子相关性惩罚机制
created: 2024-08-09
updated: 2024-08-09
tags: [因子筛选, 相关性, 多样性, 进化算法, 适应度函数]
related: [ji-ben-mian-yin-zi-wa-jue-tong-yi-kuang-jia, ic-xiang-guan-xing-yu-yin-zi-zhi-xiang-guan-xing]
sources: ["[202408090831]逐鹿Alpha专题报告二十二FactorZooII基本面因子挖掘统一框架.md"]
---
# 因子相关性惩罚机制

## 定义

在[[ji-ben-mian-yin-zi-wa-jue-tong-yi-kuang-jia|基本面因子挖掘统一框架]]中，为解决遗传规划中因子同质化问题而在适应度函数中引入的惩罚项机制。

## 核心公式

适应度计算公式：`Fitness' = Fitness - μ · Correlation`

其中：
- **μ** 为惩罚系数，取值范围0到1。μ越大对相关性惩罚越重，有利于多样性但可能牺牲整体有效性。报告中取1/2。
- **Correlation** 由两部分组成：个体与种群中其他个体的相关性、个体与已筛选因子池（factor pool）中个体的相关性

## 解决的问题

传统进化算法中，随着迭代次数增加，种群整体适应度提升，但与现有因子低相关而自身适应度不高的因子容易被淘汰，导致种群趋同。惩罚机制使高相关因子的有效适应度降低，从而保护具有差异化信息的新因子。

## 与先前方法的对比

此前研究使用退化变异和灾难算法来增强多样性（通过删除特定基因或个体），而本机制更为直接和高效——在适应度评估阶段即内嵌多样性约束。

## 相关性度量

该机制采用[[ic-xiang-guan-xing-yu-yin-zi-zhi-xiang-guan-xing|IC时间序列相关性]]替代因子值截面相关性，计算效率从O(MTP²)降至O(TP²)，其中M为股票数量（约5000），效率提升约5000倍。
