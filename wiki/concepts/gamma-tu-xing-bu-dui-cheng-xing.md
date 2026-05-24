---
type: concept
title: "Gamma（凸性/不对称性）"
created: 2021-11-14
updated: 2021-11-14
tags: [可转债, 期权, 希腊字母, 不对称性, 风险管理]
related: [theta-shi-jian-shuai-jian, yin-han-bo-dong-lv, black-scholes-mo-xing, ke-zhuan-zhai]
sources: ["[202111141423]中金固收可转债被遗忘的Theta.md"]
---
# Gamma（凸性/不对称性）

## 定义

Gamma是Delta对标的资产价格的二阶导数，即转债价格对正股价格变化的曲率。在[[ke-zhuan-zhai|可转债]]语境下，Gamma衡量转债"涨多跌少"的不对称性程度。

## 直观理解

Delta是转债对正股的一阶敏感性（平价涨1元，转债跟涨Delta元）。但Delta本身随股债性变化，这个变化幅度就是Gamma。

**数值示例**：
- 两个转债Delta均为0.5，正股各涨跌10元
- 平均Gamma均为0.02（假设线性变化）
- 上涨转债涨幅 = 0.5×10 + 0.5×0.02×10² = 5 + 1 = **6元**
- 下跌转债跌幅 = 0.5×10 - 0.5×0.02×10² = 5 - 1 = **4元**
- **涨跌各半的组合净赚2元**——这就是不对称性的价值

## 高估值对Gamma的侵蚀

核心发现：**高估值压缩Gamma，削弱不对称性保护**。

- 高[[yin-han-bo-dong-lv|隐含波动率]]环境下Gamma显著降低
- 平衡性品种受影响最大
- 当不对称性收益无法覆盖[[theta-shi-jian-shuai-jian|Theta]]（时间损耗）时，转债的风险收益比急剧恶化

## 与EasyBall策略的关系

[[zhong-jin-gu-shou|中金固收]]此前的[[easy-ball-ce-lue|EasyBall]]策略在2020年8-10月期间的主要收益来源正是Gamma不对称性——组合在正股涨跌各半的情况下，因不对称性自动获利。

## BS方程中的Gamma

在[[black-scholes-mo-xing|Black-Scholes]]框架中：

> 期权回报 = Theta（时间损耗）+ 0.5 × Gamma × 实际波动率²

这一关系说明：**转债是用时间损耗（Theta）买入不对称性（Gamma）**。高估值环境下Gamma被压缩，意味着付出同样的时间成本获得的不对称保护更少。

## 量化计算

Python矢量计算公式：

```python
gamma = N'(d1) / (S * vol * sqrt(t))
```

## 策略应用

高估值环境下的择券原则：选择Gamma相对Theta更优的品种。结合实际波动率与隐含波动率的差异，可以识别出"不对称性性价比"更高的个券。