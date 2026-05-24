---
type: concept
title: 矩阵运算统计范式
created: 2022-07-17
updated: 2022-07-17
tags: [可转债, pandas, 矩阵运算, 统计计算, Python]
related: [cb-data-lei, shuang-gao-zhuan-zhai-guo-lv, ji-cheng-bian-liang-she-ji]
sources: ["[202207171421]中金固收可转债转债数据库规范与统计案例Python实践.md"]
---
# 矩阵运算统计范式

矩阵运算统计范式是[[zhong-jin-gu-shou|中金固收]]转债数据库中进行常用统计指标计算的核心编程方法，利用pandas的`apply`/`applymap`进行矩阵级别运算，避免循环遍历。

## 核心方法

1. **applymap**：对DataFrame的每个元素逐一施加函数，用于构建筛选矩阵（如[[shuang-gao-zhuan-zhai-guo-lv|样本过滤]]中的条件判断）
2. **apply**：沿指定轴（行或列）施加函数，用于计算截面统计量（如每日均值）
3. **矩阵相乘**：利用NaN在乘法中的传播特性，实现多层条件的叠加过滤

## 典型应用

在[[cb-data-lei|cb_data类]]中，统计计算遵循统一模式：**样本筛选矩阵 × 数据矩阵 → 按行聚合统计**

```python
# 转债均价
(obj.matNormal * obj.Close).apply(np.mean, axis=1)

# 平价90~110元转债平均溢价率
(obj.matNormal * obj.ConvV.applymap(lambda x: 1 if 90 <= x < 110 else np.nan)
 * obj.ConvPrem).apply(np.mean, axis=1)

# 10日移动平均隐含波动率
(obj.matNormal * obj.ImpliedVol).apply(np.mean, axis=1).rolling(10).mean()
```

## 设计优势

- **向量化运算**：避免Python循环，利用pandas/numpy底层C实现获得高性能
- **代码简洁**：复杂的多条件筛选和聚合运算可在单行链式调用中完成
- **一致性**：所有统计指标遵循相同的计算模式，降低学习成本

## 注意事项

文中特别提醒Python不熟悉的投资者需关注`apply`与`applymap`的差异：前者沿轴操作整行/列，后者逐元素操作。