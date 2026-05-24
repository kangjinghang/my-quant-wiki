---
type: concept
title: 基金双重调整Alpha
created: 2022-05-30
updated: 2022-05-30
tags: [基金评价, Alpha, FF3, Carhart]
related: [fof-zu-he-guan-li-mo-shi, wen-jian-xing-fof-zu-he, ji-ben-mian-ba-wo-neng-li]
sources: ["[202205301456]华安金工FOF赋能绝对收益基金组合构建实战上量化绝对收益之路系列之二.md"]
---
# 基金双重调整Alpha

## 定义

在Fama-French三因子/Carhart四因子模型基础上，再对基金持仓特征（市值、账面市值比）进行横截面回归得到的纯Alpha指标。源于Busse, Jiang & Tang（2020）的论文《Double Adjusted Mutual Fund Performance》。

## 计算方法

1. **第一步：** 通过FF3/Carhart因子模型回归获取传统Alpha
2. **第二步：** 在横截面上对基金持仓特征（市值logMV、PB）进行回归
3. **分解结果：**
   - **双重调整Alpha** = 截距 + 残差（纯Alpha）
   - **特征驱动Alpha** = 因子模型Alpha - 双重调整Alpha（风格暴露带来的收益）

## 与传统Alpha的区别

传统因子模型Alpha和持仓特征方法可能都不完整——因子载荷和持仓特征并未传达完全相同的信息。在控制风险因子暴露后，持仓特征依然可以解释基金的横截面回报。双重调整法将两种风险调整方式结合，得到更纯粹的选股能力度量。

## 在FOF组合中的应用

作为[[wen-jian-xing-fof-zu-he|稳健型FOF组合]]选基因子的核心指标之一，比普通FF3 Alpha在收益风格剥离上更加纯粹，权重占比30%。搭配[[calmar-bi-lu|Calmar比率]]和持有体验类指标共同构成稳健组合的选基Alpha因子。