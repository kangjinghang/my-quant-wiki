---
type: concept
title: beDelisted函数
created: 2023-05-14
updated: 2023-05-14
tags: [可转债, 退市风险, Python, 概率计算]
related: [shi-chang-yin-su-tui-shi-gai-lv-mo-xing, bai-zhou-bo-dong-lv, ke-zhuan-zhai]
sources: ["[202305141501]中金固收可转债退市风险模型与策略的Python实践.md"]
---
# beDelisted函数

## 定义

beDelisted函数是[[shi-chang-yin-su-tui-shi-gai-lv-mo-xing|市场因素退市概率模型]]的核心计算逻辑，根据当前股价、市值、波动率和剩余期限，计算正股因交易类指标触发退市的概率。该函数取股价跌破1元和市值跌破3亿元两个概率中的较大值作为最终退市概率。

## 公式

```python
def beDelisted(s, mv, vol, t):
    p1 = stats.norm.cdf((np.log(1) - np.log(s)) / (vol * (t ** 0.5)))
    p2 = stats.norm.cdf((np.log(3) - np.log(mv)) / (vol * (t ** 0.5)))
    return max(p1, p2)
```

## 参数说明

| 参数 | 含义 | 备注 |
|------|------|------|
| s | 当前股价（元） | 越接近1，p1越大 |
| mv | 当前市值（亿元） | 越接近3，p2越大 |
| vol | 年化波动率 | 使用[[bai-zhou-bo-dong-lv|百周波动率]] |
| t | 剩余期限（年） | 取min(剩余期限, 2) |

## 数学原理

基于对数正态分布假设：若股价服从几何布朗运动，则ln(S_t/S_0)服从正态分布。函数计算的是在未来时间t内，股价跌破1元（或市值跌破3亿元）的概率，类似于Black-Scholes框架下计算"敲出"概率。

## 批量应用

在Python实践中，通过对包含所有转债数据的DataFrame进行`apply`操作，即可批量计算市场退市概率，形成完整的[[shi-chang-yin-su-tui-shi-gai-lv-mo-xing|市场因素退市概率]]数据表。