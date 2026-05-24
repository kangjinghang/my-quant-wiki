---
type: concept
title: 带约束的多元回归
created: 2021-03-07
updated: 2021-03-07
tags: [统计学, 回归分析, 量化方法]
related: [fen-bu-guo-lv-ce-suan, scipy, duo-chong-gong-xian-xing]
sources: ["[202103071445]中金固收固收固收们也换风格了吗兼论固收基金风格的分步过滤测算及Pytho.md"]
---
# 带约束的多元回归

**带约束的多元回归**是在标准多元线性回归基础上加入参数约束条件的回归方法。在基金风格归因场景中，核心约束为**系数不小于0**（即不允许"做空"某种风格），确保回归结果具有经济学可解释性。

## 在分步过滤法中的应用

在[[fen-bu-guo-lv-ce-suan|分步过滤测算]]的第三步中，经过[[zhi-shu-ti-chun|指数提纯]]后的数据需要通过带约束回归确定各风格的权重。由于 [[sklearn|sklearn]] 的 `LinearRegression` 不原生支持不等式约束，中金固收团队采用 [[scipy|scipy]] 的 `scipy.optimize.leastsq` 进行实现。

## 实现方式

通过在误差函数中添加惩罚项实现非负约束：

```python
def constrainErrV3(p, x, y, beta):
    err = list(p[0] + (p[1:] * x).sum(axis=1) - y)
    pen2 = max([-min(p[1:]), 0])  # 系数为负时惩罚
    err.append(pen2 * 100000000)  # 惩罚力度极大
    return err
```

当任何回归系数为负时，惩罚项（乘以1亿）使误差函数值剧增，从而在优化过程中将负系数排除在外。

## 经济学意义

非负约束的核心逻辑是：基金的某种风格权重不可能为负——一只基金不可能"做空"小盘股风格来获得收益。这一约束确保了回归系数可以直接解读为各风格资产的等效仓位权重。
