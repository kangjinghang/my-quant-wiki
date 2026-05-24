---
type: entity
title: Fama-French-Carhart框架
created: 2022-05-29
updated: 2022-05-29
tags: [因子模型, 学术框架, 金融学]
related: [zhai-shi-duo-yin-zi-mo-xing, zhai-ji-feng-xian-gui-yin]
sources: ["[202205291421]中金固收量化债市多因子探究基于Python实践.md"]
---
# Fama-French-Carhart框架

经典的资产定价多因子模型框架，由Eugene Fama和Kenneth French提出三因子模型（市场、规模、价值），后由Mark Carhart加入动量因子扩展为四因子模型。

## 在债市因子研究中的借鉴

[[zhong-jin-gu-shou|中金固收]]在构建[[zhai-shi-duo-yin-zi-mo-xing|债市多因子模型]]时，参照了Carhart四因子的构建方法论，将股票市场的因子框架进行债券市场适配：

| Carhart四因子（股票） | 债市四因子（债券） |
|---|---|
| 市场因子（Rm-Rf） | 市场因子（中债新综合财富指数超额收益） |
| 规模因子（SMB） | 期限因子（LMS） |
| 价值因子（HML） | 信用因子（GMP） |
| 动量因子（WML） | 动量因子（HMW） |

核心方法论借鉴包括：按分位数三分法划分多空组合、[[jiao-cha-xiang-gou-jian-fa|交叉差分]]控制其他因子影响、市值加权计算因子收益等。