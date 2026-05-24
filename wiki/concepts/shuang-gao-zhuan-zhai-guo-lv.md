---
type: concept
title: 双高转债样本过滤
created: 2022-07-17
updated: 2022-07-17
tags: [可转债, 数据清洗, 异常样本, 统计分析]
related: [cb-data-lei, ke-zhuan-zhai, ju-zhen-yun-suan-tong-ji-fan-shi]
sources: ["[202207171421]中金固收可转债转债数据库规范与统计案例Python实践.md"]
---
# 双高转债样本过滤

双高转债样本过滤是[[zhong-jin-gu-shou|中金固收]]在转债日常统计中采用的数据清洗方法，通过识别并剔除异常转债样本来保证估值指标等统计结果的准确性。

## 问题背景

近年来"双高"转债（高价格、高溢价率）会大面积干扰统计结果，同时当日没有交易的转债也不应纳入统计。这两类问题直接影响转债平均价格、溢价率等关键估值指标的计算。

## 过滤逻辑

在[[cb-data-lei|cb_data类]]中预置了两个样本筛选矩阵：

### matTrading（是否有成交）
基于成交额判断当日是否有交易，成交额>0标记为有效样本：

```python
self["Amt"].applymap(lambda x: 1 if x > 0 else np.nan)
```

### matNormal（是否非异常）
在matTrading基础上进一步剔除双高转债，满足以下**任一**条件即被标记为异常：
- 换手率 > 100%
- 价格 > 135元
- 溢价率 > 35%

最终通过矩阵相乘实现多层过滤：`matTrading * matEx`

## 应用场景

过滤后的矩阵直接参与各类统计计算：
- 转债平均价格：`(obj.matNormal * obj.Close).apply(np.mean, axis=1)`
- 平价90-110元转债平均溢价率：结合平价范围筛选后计算
- 10日移动平均隐含波动率：过滤后取均值再滚动平均

## 设计要点

过滤条件通过矩阵运算实现，避免循环遍历，体现了[[ju-zhen-yun-suan-tong-ji-fan-shi|矩阵运算统计范式]]的设计理念。两个矩阵均使用property装饰器，确保调用简洁且结果可缓存。