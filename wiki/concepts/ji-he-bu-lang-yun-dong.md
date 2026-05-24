---
type: concept
title: 几何布朗运动
created: 2020-09-08
updated: 2020-09-08
tags: [随机过程, 期权定价, 衍生品, 数值方法]
related: [meng-te-qia-luo-mo-ni, ke-zhuan-zhai-ding-jia-mo-xing, ou-shi-qi-quan-jin-si]
sources: ["[202009081056]东吴固收李勇可转债专题蒙特卡洛方法用于可转债定价.md"]
---
# 几何布朗运动

几何布朗运动（Geometric Brownian Motion, GBM）是金融工程中用于描述资产价格动态的基础随机过程，也是Black-Scholes期权定价模型的核心假设。

## 数学表达

在风险中性测度下，股价服从以下随机微分方程：

$$dS_t = rS_t dt + \sigma S_t dW_t$$

其中：
- $S_t$ 为标的资产价格
- $r$ 为无风险利率
- $\sigma$ 为波动率
- $W_t$ 为标准维纳过程（布朗运动）

离散化后可表示为：

$$S_{t+\Delta t} = S_t \exp\left[(r - \frac{\sigma^2}{2})\Delta t + \sigma \sqrt{\Delta t} \cdot Z\right]$$

其中 $Z \sim N(0,1)$ 为标准正态随机变量。

## 在可转债定价中的应用

[[dong-wu-gu-shou|东吴固收]]与[[dong-bei-gu-shou|东北固收]]的可转债定价模型均以几何布朗运动作为正股价格过程的基础假设。通过GBM生成股价路径，再结合[[ke-zhuan-zhai|可转债]]的路径依赖条款（赎回、回售、下修），利用[[meng-te-qia-luo-mo-ni|蒙特卡洛模拟]]计算每条路径上的可转债价值，最终取平均值得到理论价格。

## 离散时间步长

在东吴固收的实现中，以每日为时间步长（$\Delta t = 1/252$），对每只可转债正股模拟1000条路径至到期日，结合条款触发条件计算可转债价值。

## 理论假设与局限

- 假设波动率为常数，实际市场中波动率具有聚类性和时变性
- 假设收益率服从正态分布，忽略了厚尾特征和跳跃风险
- 不考虑利率的随机性（与[[ou-shi-qi-quan-jin-si|欧式期权近似]]假设一致）