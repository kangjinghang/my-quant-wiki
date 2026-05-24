---
type: concept
title: 正股因子映射（st.factor函数）
created: 2022-08-14
updated: 2022-08-14
tags: [可转债, 正股因子, Python, 数据处理]
related: [zhuan-zhai-yin-zi-vs-zheng-gu-yin-zi, ce-lve-he-cheng, ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia]
sources: ["[202208141421]中金转债量化策略框架20与Python实现.md"]
---
# 正股因子映射（st.factor函数）

## 定义

正股因子映射是通过辅助函数`st.factor`将正股（上市公司）的因子数据映射到对应转债标的上的一种技术机制。由于转债本身不直接具有ROE、动量、波动等基本面或技术因子，需要通过其正股代码进行桥接获取。

## 实现逻辑

1. 输入转债代码列表，通过万得（[[wan-de|Wind]]）接口获取各转债的正股代码
2. 去重后获取正股的因子数据（如ROE、动量、波动率等）
3. 将正股因子数据通过正股代码与转债代码的对应关系，映射回转债维度

## 代码结构

```python
def factor(cbCodes, fields, date, other=''):
    # 获取转债对应的正股代码
    _, dfUnderlying = w.wss(",".join(cbCodes), "underlyingcode", usedf=True)
    uniStock = list(set(dfUnderlying.UNDERLYINGCODE))
    # 获取正股因子数据
    _, dfRaw = w.wss(','.join(uniStock), fields, "tradeDate="+date+other, usedf=True)
    # 映射回转债维度
    return dfUnderlying.merge(dfRaw, left_on='UNDERLYINGCODE', right_index=True).iloc[:,1]
```

## 应用场景

正股因子映射是构建[[zhuan-zhai-yin-zi-vs-zheng-gu-yin-zi|正股因子策略]]及[[ce-lve-he-cheng|策略合成]]的基础工具。常用的正股因子包括：
- ROE（净资产收益率）
- 动量（250日收益率）
- 波动率（60日）
- 盈利预期变化
- 毛利率
- 市值比现金流