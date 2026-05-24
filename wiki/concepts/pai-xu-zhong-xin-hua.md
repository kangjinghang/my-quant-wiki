---
type: concept
title: 排序中心化
created: 2020-06-07
updated: 2020-06-07
tags: [数据预处理, 因子模型, 统计方法, 量化分析]
related: [zhuan-zhai-yin-zi-mo-xing, jia-quan-zui-xiao-er-cheng-hui-gui, zhuan-zhai-te-zhi-yin-zi]
sources: ["[202006071736]中金固收可转债转债也能做因子模型吗附简易Python框架20200607.md"]
---
# 排序中心化

## 定义

对因子数据进行排序后中心化处理的数据预处理方法，用于消除转债样本中常见的极端值影响。具体操作为：先对因子值按截面排序取百分位（rank/pct），然后减去0.5并除以标准差。

## 公式

对DataFrame按行（截面）操作：

```python
def rankCV(df):
    rk = df.rank(axis=1, pct=True)
    return (rk - 0.5).div(rk.std(axis=1), axis='rows')
```

1. `rank(axis=1, pct=True)`：按行排序并取百分位，将原始因子值映射到[0, 1]区间
2. 减去0.5：中心化，使结果围绕0对称
3. 除以行标准差：标准化，使不同因子的尺度可比

## 应用场景

在[[zhuan-zhai-yin-zi-mo-xing|转债因子模型]]中，每个风格因子在进入回归之前都需要经过排序中心化处理。转债样本中极端值非常常见（如高溢价率品种、双高品种等），直接使用原始值会严重影响回归结果。

## 与WLS的配合

排序中心化与[[jia-quan-zui-xiao-er-cheng-hui-gui|加权最小二乘回归]]（WLS）共同构成转债因子模型的两大数据预处理机制：排序中心化处理极端值问题，WLS处理异方差问题。两者配合使用保障了[[zhuan-zhai-te-zhi-yin-zi|转债特质因子]]回归结果的稳健性。

## 与传统标准化的区别

传统标准化（Z-score）直接对原始值减均值除标准差，对极端值敏感。排序中心化先将原始值映射为排序百分位，天然屏蔽了极端值的数量级影响，更适合转债这类样本分布不对称、极端值频繁出现的场景。
