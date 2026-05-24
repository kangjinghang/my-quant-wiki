---
type: concept
title: 加权最小二乘回归（WLS）
created: 2020-06-07
updated: 2020-06-07
tags: [回归分析, 因子模型, 统计方法, 量化分析]
related: [zhuan-zhai-yin-zi-mo-xing, pai-xu-zhong-xin-hua, zhuan-zhai-te-zhi-yin-zi]
sources: ["[202006071736]中金固收可转债转债也能做因子模型吗附简易Python框架20200607.md"]
---
# 加权最小二乘回归（WLS）

## 定义

在回归分析中，对每个观测值赋予不同权重的最小二乘估计方法。在[[zhuan-zhai-yin-zi-mo-xing|转债因子模型]]中，以转债存量市值的平方根作为权重进行加权回归，以解决转债样本中常见的异方差问题。

## 在转债因子模型中的应用

### 问题背景

转债数据比股票数据存在更严重的异方差性（不同转债的波动性差异极大），普通最小二乘（OLS）回归的估计效率低下，标准误不准确。

### 解决方案

- **股票模型惯例**：使用流通市值作为权重进行WLS回归
- **转债模型改进**：使用**转债存量市值**（= 转债价格 × 存量 / 100）作为权重

转债存量市值比正股流通市值更有效，t值明显更大，且与其他因子的相关性更低。

### 实现方式

在[[sklearn|sklearn]]的`LinearRegression`中，权重参数`sample_weight`传入转债存量市值的平方根并归一化：

```python
arrW = pd.np.sqrt(dfCBMV.loc[date, idx])
arrW /= arrW.sum()
lr.fit(dfX, srsReturn[idx], arrW)
```

## 与其他方法的配合

WLS回归通常与[[pai-xu-zhong-xin-hua|排序中心化]]配合使用——先对因子排序中心化消除极端值，再用WLS解决异方差问题，两者共同保障转债因子回归的稳健性。
