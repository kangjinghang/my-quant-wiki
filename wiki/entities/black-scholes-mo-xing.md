---
type: entity
title: Black-Scholes模型
created: 2023-08-13
updated: 2026-05-23
tags: ["期权定价", "衍生品", "量化模型", "金融理论"]
related: ["xi-la-zi-mu-ce-lue", "ke-zhuan-zhai-ding-jia-mo-xing", "ou-shi-qi-quan-jin-si", "xgboost", "ke-zhuan-zhai", "meng-te-qia-luo-mo-ni", "zhuan-zhai-liang-hua-fang-fa-lun", "zhong-jin-gu-shou"]
sources: ["[202308131428", "[202507271420"]中金固收可转债详解进阶策略希腊字母与EasyBallPlus.md", "[202507271420]中金固收转债转债量化模型十问.md"]
---
# Black-Scholes模型

## 概述

Black-Scholes（BS）模型是期权定价领域的经典理论框架，由Fischer Black和Myron Scholes于1973年提出。该模型通过偏微分方程描述期权价格与标的资产价格、波动率、时间、利率之间的关系，并推导出欧式看涨/看跌期权的解析解。在[[ke-zhuan-zhai|可转债]]研究中，BS模型是计算[[xi-la-zi-mu-ce-lue|希腊字母]]的核心工具。

## 在转债量化中的地位

[[zhong-jin-gu-shou|中金固收]]明确将BS模型列为转债量化入门的首要学习起点，其重要性甚至排在编程之前，原因在于：

- 转债价格的主要波动来自期权价值，拉长来看正股甚至不是最主要驱动力
- 溢价的本质是时间价值，择券本质上是在匹配时间成本和不对称性的价值
- 理解期权定价框架后，才能有效运用希腊字母策略进行转债择券

### 推荐学习路径

1. 重温BS公式的推导，重点理解偏微分方程（而非多重偏微分方程的解法）
2. 理解波动率、各希腊字母（Delta、Gamma、Theta、Vega等）的意义
3. 掌握1-2种数值解法（如二叉树模型和[[meng-te-qia-luo-mo-ni|蒙特卡洛模拟]]）

## 在可转债策略中的应用

[[zhong-jin-gu-shou|中金固收]]在希腊字母策略中并未直接使用BS公式计算理论价格与市场价格的差异，而是利用BS偏微分方程进行**驱动力分解**：

$$\frac{\partial V}{\partial t} + \frac{1}{2}\sigma^2 S^2 \frac{\partial^2 V}{\partial S^2} + rS\frac{\partial V}{\partial S} - rV = 0$$

将转债回报分解为Delta（股性）、Gamma（凸性）、Theta（时间代价）、Vega（估值敏感性）四个维度，据此构建择券框架。后续研究（如《被遗忘的Theta》《详解进阶策略：希腊字母与EasyBall Plus》）在此基础上发展了转债专属的希腊字母应用体系。

## 核心逻辑

在风险中性假设下，若正股回报为无风险收益率、波动率恰好等于隐含波动率，则转债回报等于无风险收益率。但当正股实际波动率（由[[xgboost|XGBoost]]预测）明显大于隐含波动率时，该等式被打破，产生超额回报机会。

## 与其他定价模型的关系

- 与[[ke-zhuan-zhai-ding-jia-mo-xing|东北固收可转债定价模型]]不同：东北固收采用[[meng-te-qia-luo-mo-ni|蒙特卡洛模拟]]直接计算理论价格，而中金固收利用BS偏微分方程进行驱动力分解
- 与[[ou-shi-qi-quan-jin-si|欧式期权近似]]一致：BS模型本身针对欧式期权，应用于转债时同样需接受转股权为美式期权的简化假设