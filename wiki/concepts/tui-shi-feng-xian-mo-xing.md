---
type: concept
title: 退市风险模型（不退市概率）
created: 2024-02-25
updated: 2024-02-25
tags: [可转债, 退市风险, 定价模型, Python, BS模型]
related: [zhuan-zhai-san-duan-fan-she-hang-kuang-jia, fu-gamma, ke-zhuan-zhai-ding-jia-mo-xing, ke-zhuan-zhai]
sources: ["[202402252225]中金可转债反弹开启转债的三段反射弧框架.md"]
---
# 退市风险模型（不退市概率）

## 定义

退市风险模型是对传统BS可转债定价模型的修正，通过引入"不退市概率"$N(d3)$来量化全面注册制下退市常态化对转债价值的影响。该模型由[[zhong-jin-gu-shou|中金固收]]团队于2024年提出。

## 背景

在全面注册制下，退市规则更加严格：当股价接近1元面值或市值接近3亿元时，退市风险急剧上升。传统BS模型未考虑退市风险，导致对低价转债的定价出现系统性偏差。

## 核心公式

不退市概率函数：

$$N(d3) = N\left(\frac{\ln(S/K)}{\sigma_{his} \cdot \sqrt{t}}\right)$$

其中：
- $S$ 为平价
- $K$ 为退市条件触发时的转债平价（即退市线）
- $\sigma_{his}$ 为历史波动率
- $t$ 为剩余期限

含退市风险修正的转债价值：

$$V_{修正} = f \cdot g + \text{附加项}$$

其中$f$为不考虑退市风险的BS公式价值，$g = N(d3)$为不退市概率函数。

## Python实现

```python
from scipy.stats import norm
import numpy as np

def 不退市概率(S, K, vol_his, t):
    d3 = np.log(S/K) / vol_his / t ** 0.5
    return norm.cdf(d3)

def bsCB(s, x, t, vol, rf):
    d1 = (np.log(s / x) + (rf + 0.5 * (vol ** 2)) * t) / (np.sqrt(t) * vol)
    d2 = d1 - vol * np.sqrt(t)
    return s * norm.cdf(d1) + x * np.exp(-r * t) * (1 - norm.cdf(d2))

def delta(s, x, t, vol, rf, k, vol_his):
    d1 = (np.log(s/x) + rf + 0.5 * t * vol ** 2) / (vol * t ** 0.5)
    d3 = np.log(s/k) / vol_his / t ** 0.5
    price = bsCB(s, x, t, vol, rf)
    return norm.cdf(d1) * 不退市概率(S, K, vol_his, t) + \
    norm.pdf(d3) * price / (s * vol * t ** 0.5)

def gamma(s, x, t, vol, rf, k, vol_his):
    ret = delta(s * np.exp(vol_his), x, t, vol, rf, k, vol_his) - \
    delta(s * np.exp(-vol_his), x, t, vol, rf, k, vol_his)
    ret /= s * (np.exp(vol_his) - np.exp(-vol_his))
    return ret
```

## 与传统模型的关系

本模型是对[[ke-zhuan-zhai-ding-jia-mo-xing|可转债定价模型]]的重要补充。传统模型关注[[xia-xiu-gai-lv|下修概率]]对定价的影响，本模型则从退市风险角度进行了补充，两者可叠加使用以提高定价精度。

## 实证结果

基于2024年2月19日市场截面数据：
- 部分低价券修正后Delta明显高于纯BS公式计算值，甚至超过1
- 部分品种已出现[[fu-gamma|负Gamma]]，表明持仓效率正在下降