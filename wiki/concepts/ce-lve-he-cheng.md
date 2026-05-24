---
type: concept
title: 策略合成（synthesis）
created: 2022-08-14
updated: 2022-08-14
tags: [可转债, 量化策略, 策略组合, Python, 回测框架]
related: [ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia, easy-ball-ce-lve-shuang-pai-ming-fa, zhuan-zhai-yin-zi-vs-zheng-gu-yin-zi]
sources: ["[202208141421]中金转债量化策略框架20与Python实现.md"]
---
# 策略合成（synthesis）

## 定义

策略合成是[[ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia|可转债策略回测框架]]2.0版本的核心新增功能，用于将[[zhuan-zhai-yin-zi|转债因子]]策略与[[zheng-gu-yin-zi|正股因子]]策略进行程序化组合。该功能的引入解决了单一正股因子显著性弱、需与转债因子协同使用的问题。

## 两种合成模式

### 顺序过滤（Serial）

按策略列表顺序依次筛选，前一步的输出作为后一步的输入。例如先通过[[easy-ball-ce-lve-shuang-pai-ming-fa|EasyBall]]筛选出低估值品种，再在其中选择高动量品种。任一步骤返回空集则终止。

```python
# Serial模式的核心逻辑
def myFunc(data, ac, date, codes, ass):
    for s in obj.strategys:
        codes = s(data, ac, date, codes, ass)
        if len(codes) == 0:
            return []
    return codes
```

### 取交集（Intersection）

各策略独立从全量样本中筛选，最终取所有策略选出品种的交集。

```python
# Intersection模式的核心逻辑
def myFunc(data, ac, date, codes, ass):
    ret = set(codes)
    for s in obj.strategys:
        t = s(data, ac, date, codes, ass)
        ret = ret.intersection(t)
    return list(ret)
```

## 使用场景

策略合成的核心价值在于：正股因子虽然在独立使用时显著性远弱于转债因子，但与EasyBall等转债因子策略结合后，可以起到收益增强作用。实证表明，以下正股因子与EasyBall合成后有效：
- 盈利预期变化（6个月尺度优于1个月）
- 毛利率
- 动量（250日）
- 波动率（60日高波动）

## 设计哲学

策略合成延续了[[han-shu-shi-bian-cheng-jie-kou|函数式编程接口]]的设计哲学，将各策略函数作为参数传入合成对象，实现策略逻辑与框架核心的解耦。