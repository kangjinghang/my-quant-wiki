---
type: concept
title: 特异性收益
created: 2024-01-29
updated: 2024-01-29
tags: [风险模型, 多因子, 残差]
related: [ke-zhuan-zhai-feng-xian-mo-xing, barra-duo-yin-zi-feng-xian-mo-xing]
sources: ["[202401291910]可转债风险模型构建与应用可转债量化系列之二.md"]
---
# 特异性收益

在[[barra-duo-yin-zi-feng-xian-mo-xing|Barra多因子风险模型]]框架中，个股/个券收益中**不能被共同因子解释的残余部分**。

## 定义

$$u_n = r_n - \sum_{k=1}^{K} X_{nk} f_k$$

代表个股/个券特有的alpha、特殊事件所带来的收益波动。

## 特征

- 在[[ke-zhuan-zhai-feng-xian-mo-xing|可转债风险模型]]中，特异性收益的加权均值为0
- 具有自相关性，需进行Newey-West调整
- 新上市或重大事件个券的特异性收益可能出现空值或异常波动，需通过结构化模型调整
- 极端特异性波动率存在向均值回归的趋势，需进行[[bei-ye-si-shou-suo|贝叶斯收缩]]

## 在可转债模型中的表现

- 可转债风险模型R²均值仅33.73%，意味着超**66%**的收益变异由特异性收益解释
- 这表明共同因子对转债的解释力有限，转债的"债券属性"（信用风险、下修条款、转股溢价等）可能未被现有因子体系充分捕获