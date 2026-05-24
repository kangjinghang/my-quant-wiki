---
type: concept
title: Signature（路径签名）
created: 2023-09-08
updated: 2023-09-08
tags: [数学工具, 特征提取, 粗糙路径理论, 机器学习, 高频数据]
related: [log-signature-dui-shu-qian-ming, logsig-rnn-mo-xing, signatory-ku, gao-pin-shu-ju-di-pin-yin-zi, cong-ming-qian-yin-zi]
sources: ["[202309081858]基于LogsigRNN的高频数据低频化选股因子机器学习系列之三.md"]
---
# Signature（路径签名）

## 概述

Signature（路径签名）是粗糙路径理论中的核心数学工具，由Terry Lyons等数学家发展。它将多维时间序列（路径）映射为一个特征集，作为路径的"天然指纹"。Signature方法是一种非参数方法，从数据序列中提取有效特征，将原始数据转化为特征集作为机器学习模型的输入。

## 核心性质

### 唯一性
Signature与路径几乎一一对应（在时间重参数化下不变），即Signature蕴含了路径中的绝大部分信息，能在很大程度上重建原始路径。

### 普适性
Signature具有普适性（Universality），可通过高阶项的线性组合表示复杂的非线性关系。这意味着搭配线性模型（如Lasso回归）便可在一定意义下估计基于路径的连续函数。

### 分段性
Signature满足Chen关系，即整条路径的Signature等于各段路径Signature的张量积。这使得可以分段计算后合并，极大简化了实际计算。

### 截断
实际应用中取有限阶截断（如4阶），截断Signature可视为路径在低维空间中的映射。

## 各阶含义

- **一阶项**：路径在各分量上的增量（如价格变化、成交量变化）
- **二阶项**：路径与直线围成的符号面积（Levy面积），描述两个分量之间的耦合变化模式
- **高阶项**：更高阶的符号面积，对路径形状的刻画更加精细，但信息量相对低阶项递减

## 在量化投资中的应用

[[dong-bei-zheng-quan-jin-gong-zu|东北金工]]团队在2023年报告中首次系统将Signature方法应用于A股选股：

1. **Sig_week因子**：对5分钟量价数据流计算4阶截断Signature，通过Lasso回归构建周度选股因子（Rank IC 0.0515，ICIR 0.7762）
2. **数据分类实验**：发现依赖对数价格信息的Signature因子表现最优，表明对数价格的二次变差（Quadratic variation）或高次变差对未来收益有显著预测作用
3. **特征提取**：Signature作为高频数据的自然特征集，相比传统聚合方法（均值/标准差）保留了更全面的路径信息

## 与其他方法的对比

| 维度 | Signature方法 | 传统聚合（均值/标准差） | [[cong-ming-qian-yin-zi|聪明钱因子]]方法 |
|---|---|---|---|
| 信息保留 | 全面（路径指纹） | 仅特定统计量 | 特定交易行为指标 |
| 可解释性 | 中等（各阶有数学含义） | 高 | 高（机构行为逻辑） |
| 模型依赖 | 线性模型即可 | 视方法而定 | 需要阈值与排序逻辑 |
| 数据要求 | 高维量价序列 | 高频数据 | 分钟级行情 |

## 计算工具

[[signatory-ku|Signatory库]]是当前主流的Signature计算工具，基于PyTorch，支持GPU加速和自动微分。