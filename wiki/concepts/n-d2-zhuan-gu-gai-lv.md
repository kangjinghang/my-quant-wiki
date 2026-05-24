---
type: concept
title: "N(d2)转股概率"
created: 2023-12-17
updated: 2023-12-17
tags: [可转债, BS模型, 期权定价, 转股概率]
related: [zhen-shi-shou-yi-lv, ou-shi-qi-quan-jin-si, ke-zhuan-zhai-ding-jia-mo-xing]
sources: ["[202312171426]中金固收可转债与纯债怎么比低价券的真实收益率.md"]
---
# N(d2)转股概率

## 定义

利用Black-Scholes期权定价模型中N(d2)统计量——即期权在到期时处于实值状态的概率——来估算[[ke-zhuan-zhai|可转债]]最终转股的概率。由[[zhong-jin-gu-shou|中金固收]]团队在[[zhen-shi-shou-yi-lv|真实收益率]]框架中引入。

## 理论基础

在BS模型中：
$$d_2 = \frac{\ln(S/X) + (r - \frac{1}{2}\sigma^2)T}{\sigma\sqrt{T}}$$

N(d2)表示在风险中性测度下，期权到期时标的资产价格高于行权价格的概率。将其应用于转债，即估算转债在到期时平价超过到期赎回价（含补偿利率）的概率，作为转股概率的近似。

## 与现有概念的关系

维基中已有[[ou-shi-qi-quan-jin-si|欧式期权近似]]概念，用于将转债转股权简化为欧式看涨期权进行定价。N(d2)转股概率同样基于BS模型框架，但侧重于概率估算而非定价本身，两者视角互补而非矛盾。

## 参数设定

| 参数 | 含义 | 取值方式 |
|------|------|----------|
| S | 标的资产价格 | 转债平价（转换价值） |
| X | 行权价格 | 含补偿利率的到期赎回价格 |
| T | 剩余期限 | 实际剩余期限扣减1.5年 |
| σ | 波动率 | 正股过去180日年化波动率 |
| r | 贴现率 | 同期限同评级公司债到期收益率 |

## Python实现

```python
def calNd2(s, x, t, vol, r):
    d1 = (np.log(s / x) + (r + 0.5 * (vol ** 2)) * t) / (np.sqrt(t) * vol)
    d2 = d1 - vol * np.sqrt(t)
    return norm.cdf(d2)
```

## 意义

将期权定价理论中的概率维度引入转债债性分析，使得[[zhai-xing-zhuan-zhai|债性转债]]的潜在转股收益得以量化，为[[zhen-shi-shou-yi-lv|真实收益率]]的计算提供核心输入变量。