---
type: entity
title: sklearn（scikit-learn）
created: 2019-07-29
updated: 2026-05-21
tags: [Python库, 机器学习, 量化工具, 回归分析]
related: [python-bian-cheng-yu-yan, cl-gui-yin-mo-xing, xin-quan-ding-wei-fang-fa]
sources: ["[201907291729]中金固收可转债转债基金择时择券能力如何区分及Python实现方法2019.md", "[201911101430]中金固收可转债新券定位方法边际变化与python实现20191110.md"]
---
# sklearn（scikit-learn）

[[python-bian-cheng-yu-yan|Python]]生态中最广泛使用的机器学习库，提供分类、回归、聚类等算法的统一接口。在本维基记录的量化研究中，主要用于回归分析和预测建模。

## 应用场景

### CL模型回归计算

在[[cl-gui-yin-mo-xing|CL模型（Chang-Lewellen归因模型）]]中，使用sklearn的`LinearRegression`对转债基金收益进行归因分析，分离[[择时能力]]与[[择券能力]]。关键使用技巧：

- **设置`fit_intercept=False`**：不自动添加截距项，而是通过手动在特征矩阵中加入全1列（`dfX['Ones'] = 1.0`）来实现截距，便于与其他系数统一获取
- **输出`lr.coef_`**：直接获取所有回归系数（含Alpha、β1、β2），效率高且代码简洁
- 收益率乘以100以百分比形式输入回归

```python
from sklearn.linear_model import LinearRegression
lr = LinearRegression(fit_intercept=False)
lr.fit(dfX.values, pctNav.values * 100.0)
```

### 新券OLS回归定价

在[[xin-quan-ding-wei-fang-fa|新券定位方法（KNN+OLS法）]]中，使用`sklearn.linear_model.LinearRegression`进行溢价率与平价的线性回归拟合，回归系数用于预测新券合理价位。具体用法：

- **`fit_intercept=False`**：手动添加常数项列（ones），通过截距为False的设置实现带截距的回归
- **输入特征**：常数项和平价水平
- **输出目标**：转股溢价率