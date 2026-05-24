---
type: concept
title: 平价-溢价率拟合曲线
created: 2021-04-18
updated: 2021-04-18
tags: [可转债, 估值, OLS回归, 曲线拟合]
related: [knn-jin-lin-fen-zu-ding-jia-fa, ke-zhuan-zhai, sklearn]
sources: ["[202104181424]中金固收可转债至少有错位低估策略优化与Python实现.md"]
---
# 平价-溢价率拟合曲线

## 定义

以转债平价为自变量x、溢价率为因变量y，通过OLS回归拟合的估值曲线方程。数学形式为：

$$y = a + bx + c/x + dx^2$$

其中y为溢价率（%），x为平价。

## 在分组定价法中的角色

该曲线是[[knn-jin-lin-fen-zu-ding-jia-fa|KNN近邻分组定价法]]的数学核心，将主观的估值判断转化为可量化的偏离度指标。对每只转债的K个近邻拟合该曲线后，即可计算个券理论估值：

$$v = conv \times (1 + (a + b \cdot conv + c / conv) / 100)$$

其中conv为平价值，v为理论价格。实际价格与理论价格的差值即为高估/低估程度。

## Python实现

使用[[sklearn|sklearn]]的`LinearRegression`（设置`fit_intercept=False`）进行拟合。将方程改写为线性形式，构造特征矩阵`[ones, conv, 1/conv]`（代码中未使用x²项），用最小二乘法求解系数。

```python
def olsForGroup(dfKnnData, conv):
    dfKnnData['ones'] = 1.0
    dfKnnData['1/conv'] = 1.0 / dfKnnData["conv"]
    lr = LinearRegression(fit_intercept=False)
    lr.fit(dfKnnData.loc[:,['ones','conv','1/conv']].values, dfKnnData['prem'].values)
    coef = lr.coef_
    return conv * (1 + (coef[0] + coef[1] * conv + coef[2] / conv) / 100.0), lr.coef_
```

## 经济含义

该曲线反映了转债平价与溢价率之间的非线性关系：平价极低时溢价率较高（债底保护），平价极高时溢价率趋近于零（接近股性）。曲线下方的个券即为相对低估品种。