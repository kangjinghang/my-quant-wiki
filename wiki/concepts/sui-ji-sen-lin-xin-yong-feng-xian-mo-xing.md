---
type: concept
title: 随机森林信用风险模型
created: 2023-04-23
updated: 2023-04-23
tags: [可转债, 信用风险, 机器学习, 随机森林, sklearn]
related: [ke-zhuan-zhai, sklearn, shuang-di-ce-lue]
sources: ["[202304231439]中金固收可转债谈近期低类策略的迷失.md"]
---
# 随机森林信用风险模型

## 定义

一种用于定量评估可转债信用风险的机器学习模型，由[[zhong-jin-gu-shou|中金固收]]团队提出。使用[[sklearn|sklearn（scikit-learn）]]的`RandomForestRegressor`，以9个财务指标为特征，对转债的隐含违约率进行回归建模。

## 建模目标

**因变量（y）**：中债隐含违约率——由中债估值的转债价格反推的违约概率，反映了市场对转债信用风险的定价。

**自变量（X）**：9个财务指标

| 指标 | 含义 |
|------|------|
| 净债务比EBITDA | 杠杆水平 |
| 财务费用比EBITDA | 利息负担 |
| 总债务比总资本 | 资本结构 |
| EBITDA利润率 | 盈利能力 |
| 速动比率 | 短期偿债能力 |
| 现金短期债务比 | 流动性覆盖 |
| 对数营收规模 | 规模效应 |
| 对数总资产 | 规模效应 |
| ROA | 资产回报率 |

## 实现细节

```python
def trainTree(X, y):
    scaler = StandardScaler()
    scaler.fit(X)
    X_scaled = scaler.transform(X)
    
    X_train, X_test, y_train, y_test = train_test_split(
        X_scaled, y, test_size=0.15, random_state=0)
    regr = RandomForestRegressor(min_samples_leaf=4)
    regr.fit(X_train, y_train)
```

- 数据标准化：使用`StandardScaler`对特征进行Z-score标准化
- 训练/测试分割：85%/15%，随机种子设为0
- 模型参数：`min_samples_leaf=4`，防止过拟合

## 应用场景

该模型的主要用途不是精确预测违约概率，而是**圈定极少数高风险券的范围**：

1. 在低类策略（如[[shuang-di-ce-lue|双低策略]]）中过滤信用风险品种
2. 替代主观判断，为量化投资者提供信用风险的定量参考
3. 避免因过度规避信用风险而确定性伤害组合回报

## 局限性

- 转债违约和退市事件在历史上极为罕见，正样本不足可能导致模型识别能力受限
- 中债隐含违约率本身是市场定价的结果，可能存在滞后或偏差
- 模型样本外长期有效性未经验证
- 9个财务指标基于季报数据，存在更新频率低和时滞问题