---
type: concept
title: EasyBall策略（双排名法）
created: 2022-08-14
updated: 2022-08-14
tags: [可转债, 量化策略, 选券方法, 转债因子]
related: [ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia, zhuan-zhai-yin-zi-vs-zheng-gu-yin-zi, gu-zhai-xing-hua-fen, ce-lve-he-cheng]
sources: ["[202208141421]中金转债量化策略框架20与Python实现.md"]
---
# EasyBall策略（双排名法）

## 定义

EasyBall策略是[[zhong-jin-gu-shou|中金固收]]团队推荐的可转债核心选券方法，采用"双排名法"实现：将每只转债的价格排名与溢价率排名相加，取综合排名靠前50%的品种。该方法安全性不输低价策略，收益性与低溢价策略差距极小，且策略容量大，被定位为高容量"基底"策略。

## 计算逻辑

1. 计算每只个券价格在全体转债中的排名（从小到大），记做 RankClose
2. 计算每只个券溢价率在全体转债中的排名（从小到大），记做 RankPrem
3. 将 RankClose 与 RankPrem 加总，记做 TR
4. 在每个换仓日取 TR 靠前的50%品种

## Python实现

```python
def easyBall(data, allCodes, date, codes, dfAsset):
    TR = data.Close.loc[date, codes].rank()
    TR += data.ConvPrem.loc[date, codes].rank()
    return TR[TR < TR.quantile(0.5)].index

测算结果 = cb.frameStrategy(data, selMethod=easyBall)
```

## 关键特性

### 非单调性

EasyBall策略存在一个反直觉的重要特征：**取30%的效果并不优于50%**。这与"因子越极致越好"的一般预期相悖。[[zhong-jin-gu-shou|中金固收]]团队对此的解释是：该策略的核心优势在于**剔除高估值**品种，而"更低"并不意味"更好"。

### 基底策略定位

EasyBall策略的高容量特性使其适合作为更复杂策略的"基底"。通过与[[zheng-gu-yin-zi|正股因子]]策略的[[ce-lve-he-cheng|合成]]，可以在保留EasyBall安全边际的同时进一步提升收益和卡玛比率。实证表明，盈利预期变化、毛利率、动量、波动等正股因子均能在EasyBall基础上提供增量贡献。

### 与其他"低"类策略对比

| 策略 | 特点 |
|------|------|
| **低价策略** | 降低波动但无法显著限制最大回撤，极端情形下债底保护有限 |
| **低溢价策略** | 绝对回报可战胜指数，但回撤超20%，卡玛比仍优于低价 |
| **EasyBall** | 安全性不输低价，收益性接近低溢价，容量最大 |
| **双低（120元+15%溢价率）** | 效果更好但出勤率低、策略容量小 |