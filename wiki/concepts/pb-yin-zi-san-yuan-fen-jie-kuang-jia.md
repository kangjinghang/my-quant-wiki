---
type: concept
title: PB因子三元分解框架
created: 2023-12-20
updated: 2023-12-20
tags: [估值因子, PB分解, 因子重构, 量化选股]
related: [val-yin-zi, mv-yin-zi, vts-b-yin-zi, v-vts-yin-zi, gong-si-zhen-shi-jia-zhi-gu-ji-mo-xing]
sources: ["[202312201517]华安金工PB之变精细分拆新生华彩量化研究系列报告之十三.md"]
---
# PB因子三元分解框架

## 定义

将传统PB对数从空间与时间两个维度进行精细拆解，把ln(PB) = ln(M/B)分解为三个独立组成部分：

$$ln(M/B) = \underbrace{(m - v)}_{M/V} + \underbrace{(v - v_{ts})}_{V/V_{ts}} + \underbrace{(v_{ts} - b)}_{V_{ts}/B}$$

### 三大组成部分

1. **M/V（公司特定估值偏差）**：市值与[[gong-si-zhen-shi-jia-zhi-gu-ji-mo-xing|公司"真实价值"估计模型]]拟合值之比，属于"空间概念"的误差，反映市场对公司的定价偏差。Rank IC -5.2%，是PB选股能力的主要来源。

2. **V/Vts（行业时序估值偏差）**：当前基本面估值与基于历史行业乘数的长期价值之比，属于"时间概念"的行业误差。Rank IC接近0，是PB中的主要**干扰项**。

3. **Vts/B（行业增长潜力）**：基于行业历史估值乘数均值计算的长期价值与账面价值之比，反映行业一般特征赋予公司的"估值潜力"。Rank IC 3.6%，具有**正向**选股能力。

## 核心发现

- PB的选股贡献主要来自[[mv-yin-zi|M/V因子]]，V/B对PB为负贡献
- V/B中的[[v-vts-yin-zi|V/Vts]]是主要干扰源，剔除后的[[vts-b-yin-zi|Vts/B]]具有正向预测能力
- 将M/V与Vts/B合并构建的[[val-yin-zi|VAL因子]]全面超越传统PB

## 方法论意义

该框架从空间维度（公司特定偏差）和时间维度（行业时序偏差）两个角度剥离PB中的估值噪声，为估值因子改进提供了系统化的方法论路径。这与[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]提出的[[dong-tai-jia-zhi-tou-zi|动态价值投资]]（[[gu-zhi-bian-dong-yin-zi-dep|dEP因子]]）形成了互补——前者从PB内部精细拆解，后者从EP时序变化角度切入。

## 来源

[[hua-an-jin-gong|华安金工]]2023年12月发布的《PB之变：精细分拆，新生华彩》报告首次系统提出此框架。