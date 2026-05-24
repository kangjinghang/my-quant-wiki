---
type: concept
title: 双变量估值因子
created: 2024-09-18
updated: 2024-09-18
tags: [估值因子, 因子构建, 量化选股]
related: [gao-si-zhi-fang-fa, gu-zhi-yin-zi-ep-bp, dong-bei-zheng-quan-jin-gong-tuan-dui]
sources: ["[202409182003]基于高斯秩的估值因子改进.md"]
---
# 双变量估值因子

双变量估值因子是[[dong-bei-zheng-quan-jin-gong-tuan-dui|东北金工]]团队在[[gao-si-zhi-fang-fa|高斯秩方法]]框架下提出的创新复合估值因子，同时纳入净利润TTM和净资产两个基本面维度。

## 构建逻辑

回归方程形式：

$$mv = \beta_1 \cdot np + \beta_2 \cdot bv + \varepsilon$$

其中，mv为总市值的高斯秩，np为净利润TTM的高斯秩，bv为净资产的高斯秩，残差项ε即为因子值。

为解决净利润TTM与净资产之间的共线性问题，构建过程中对np和bv进行了施密特正交化处理。

## 回测表现（2016.1-2024.9）

| 指标 | 数值 |
|------|------|
| 月均RankIC | -7.73% |
| ICIR | -0.84 |
| 年化超额收益率 | 5.29% |
| 超额夏普比率 | 1.60 |
| 超额卡玛比率 | 1.12 |

## 分域特征

- **中小市值域**（[[zhong-zheng-1000-zhi-shu|中证1000]]、[[guo-zheng-2000-zhi-shu|国证2000]]）表现优异，国证2000域内月均RankIC达-7.99%，超额年化收益5.33%
- **大盘域**（[[hu-shen-300-zhi-shu|沪深300]]、[[zhong-zheng-500-zhi-shu|中证500]]）选股能力提升有限，印证了大盘股定价效率更高的假设
- **分行业**表现最佳的行业为建筑、家电、电力及公用事业（基于[[zhong-xin-yi-ji-hang-ye-zhi-shu|中信一级行业]]分类）

## 因子相关性

与价值类因子（如传统PE、PB）相关性较高，但选股能力明显优于传统价值因子。与市值因子相关性较高，测试中已做市值中性化处理。整体而言，双变量估值因子对传统因子具有较大的信息增量。
