---
type: concept
title: "负Gamma（Negative Gamma）"
created: 2024-02-25
updated: 2024-02-25
tags: [可转债, 期权希腊字母, Gamma, 反弹策略]
related: [zhuan-zhai-san-duan-fan-she-hang-kuang-jia, tui-shi-feng-xian-mo-xing, ke-zhuan-zhai]
sources: ["[202402252225]中金可转债反弹开启转债的三段反射弧框架.md"]
---
# 负Gamma（Negative Gamma）

## 定义

在可转债语境下，负Gamma指随着正股价格上涨，转债对正股的敏感度（Delta）反而下降的现象。这是[[zhuan-zhai-san-duan-fan-she-hang-kuang-jia|转债"三段反射弧"框架]]中第二阶段的核心特征。

## 产生机理

低价转债处于退市边缘时，退市风险赋予其额外的"弹性"（Delta甚至可超过1）。但随着股价上涨远离退市线：
1. 退市风险消退，由退市风险贡献的额外弹性逐渐消失
2. 高溢价率持续侵蚀正股上涨带来的收益
3. 若下修可能性低，溢价率无法通过条款博弈消化

这三重因素叠加，导致Delta随股价上涨而下降，即出现负Gamma。

## 实战意义

报告强调Gamma比Delta更重要——Delta的发挥依赖股价方向，而Gamma只需波动即可产生影响。负Gamma意味着：
- 持仓效率持续降低
- 即使正股继续上涨，转债收益也会递减
- 应及时从这类品种向平衡性/股性品种转移

## 识别标准

对于不使用复杂代码的投资者，简化识别标准为：
- **高溢价率**（超过50%）
- **下修可能性低**（不符合下修条件的品种）

## 计算方法

通过[[tui-shi-feng-xian-mo-xing|退市风险模型]]中的数值差分法计算：

$$\Gamma = \frac{\Delta(S \cdot e^{\sigma}) - \Delta(S \cdot e^{-\sigma})}{S \cdot (e^{\sigma} - e^{-\sigma})}$$

其中$\sigma$取历史波动率，间隔为一倍标准差。