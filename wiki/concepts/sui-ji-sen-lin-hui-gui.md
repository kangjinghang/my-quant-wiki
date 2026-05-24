---
type: concept
title: 随机森林回归
created: 2023-05-14
updated: 2023-05-14
tags: [机器学习, 随机森林, sklearn, 可转债]
related: [cai-wu-yin-su-tui-shi-gai-lv-mo-xing, sklearn, ke-zhuan-zhai]
sources: ["[202305141501]中金固收可转债退市风险模型与策略的Python实践.md"]
---
# 随机森林回归

## 定义

随机森林回归是一种集成学习方法，通过构建多棵决策树并取其预测平均值来进行回归预测。在本维基语境中，特指[[zhong-jin-gu-shou|中金固收]]在[[cai-wu-yin-su-tui-shi-gai-lv-mo-xing|财务因素退市概率模型]]中使用的RandomForestRegressor实现。

## 选型理由

[[zhong-jin-gu-shou|中金固收]]选择随机森林而非Transformer或Attention机制的理由：
1. 财务退市预测任务相对简单
2. 数据量并不非常大
3. 随机森林在该数据体量下表现较好
4. 简易性和过拟合风险可控

## 关键参数

```python
from sklearn.ensemble import RandomForestRegressor
regr = RandomForestRegressor(min_samples_leaf=4)
```

- **min_samples_leaf=4**：叶节点最小样本数为4，用于控制过拟合
- 其余参数使用默认值

## 数据预处理

使用[[sklearn|sklearn]]的StandardScaler进行特征标准化：
```python
scaler = StandardScaler()
scaler.fit(X)
X_scaled = scaler.transform(X)
```

数据分割采用85%训练集/15%测试集，`random_state=0`确保可复现。

## 训练效果

- 训练集R²：>75%
- 测试集R²：>75%
- 预测值与实际值之间呈明显单调关系（散点图验证）
- 对仅需提示少数个券风险的转债投资者而言，足以达到效果

## 与其他sklearn应用的对比

此前维基记录的[[sklearn|sklearn]]应用场景为CL模型回归（[[cl-gui-yin-mo-xing|CL模型]]），本次新增了随机森林回归在信用风险预测中的应用，丰富了sklearn在量化投资中的使用场景。