---
type: concept
title: "Theta（时间衰减）"
created: 2021-11-14
updated: 2021-11-14
tags: [可转债, 期权, 希腊字母, 时间价值, 风险管理]
related: [gamma-tu-xing-bu-dui-cheng-xing, yin-han-bo-dong-lv, black-scholes-mo-xing, ke-zhuan-zhai, ke-zhuan-zhai-ding-jia-mo-xing]
sources: ["[202111141423]中金固收可转债被遗忘的Theta.md"]
---
# Theta（时间衰减）

## 定义

Theta是期权价值相对时间的一阶导数，表征价值随时间的自然流失速度。在[[ke-zhuan-zhai|可转债]]语境下，Theta衡量转债每天因时间流逝而损失的价值。

## 在可转债中的表现

Theta的主要实现形式是**双侧溢价率（股、债）的压缩**，并在转债结束（到期、赎回或回售）时最终归零。

### 关键特征

1. **与估值近似线性相关**：高估值→高Theta→高"静置成本"。同样4年剩余期限的品种，不同[[yin-han-bo-dong-lv|隐含波动率]]下Theta差异显著。

2. **非线性飙升**：随着到期日临近，Theta绝对值非线性拔升。高估值环境下（隐含波动率超30%），平衡性品种从第2年开始Theta快速攀升，最后两年年化损耗可达10%以上。

3. **对债性品种更致命**：虽然债性品种Theta绝对值更小，但相对于本就微薄的YTM（如长久转债仅3.18%），每年2%的静置成本占比极为奢侈。

## BS方程中的Theta

在[[black-scholes-mo-xing|Black-Scholes]]偏微分方程中，Theta是价值时间损耗项：

> **转债收益 = 正股回报 + 实际弹性贡献 - Theta（时间损耗） + 估值变动**

这一恒等式揭示了转债收益的三条来源路径，仅依赖"估值维持"是不够的，必须通过正股弹性弥补Theta损耗。

## 核心观点

> 转债不是时间的"朋友"，转债要对抗的，恰好就是时间带来的自然损耗。高估值常态化意味着投资者每天都在支付更高的静置成本。

## 量化计算

[[zhong-jin-gu-shou|中金固收]]提供的Python矢量计算公式：

```python
theta = -0.5 * S * vol * N'(d1) / sqrt(t) - r * X * exp(-r*t) * N(d2)
```

其中N'(d1)为标准正态密度函数，N(d2)为标准正态累积分布函数。

## 策略应用

基于Theta的择券策略核心逻辑：选择Theta损耗相对于实际弹性回报更优的品种，即"用较少的时间成本换取较大的不对称收益"。与[[gamma-tu-xing-bu-dui-cheng-xing|Gamma]]结合使用效果更佳，在高估值环境下优于[[easy-ball-ce-lue|EasyBall]]策略。