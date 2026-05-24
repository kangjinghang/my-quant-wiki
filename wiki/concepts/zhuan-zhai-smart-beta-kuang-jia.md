---
type: concept
title: 转债Smart Beta框架
created: 2023-03-12
updated: 2023-03-12
tags: [可转债, 动态配置, SmartBeta, 策略框架]
related: [easy-ball-ce-lue, xi-la-zi-mu-ce-lue-zhuan-zhai, hang-ye-fen-hua-du, zhong-zheng-1000-zhi-shu, ke-zhuan-zhai]
sources: ["[202303121429]中金可转债浅谈策略适用性与SmartBeta.md"]
---
# 转债Smart Beta框架

转债Smart Beta框架是[[zhong-jin-gu-shou|中金固收]]于2023年提出的动态策略配置体系，通过判断市场状态在不同转债策略间动态切换，解决单一策略的失效期问题。

## 设计逻辑

框架基于两个维度判断市场状态：

### 维度一：股市趋势（牛熊判断）
- **指标**：[[zhong-zheng-1000-zhi-shu|中证1000指数]]120日均线与20日均线相对位置
- **逻辑**：短均线显著跑越长均线为涨势，反之为跌势（与MACD逻辑一致）
- **作用**：决定是否需要防御

### 维度二：行情结构（Beta vs 结构）
- **指标**：[[hang-ye-fen-hua-du|行业分化度]]（基于PCA计算）
- **逻辑**：分化度高表明存在明确主线（结构行情），分化度低表明涨跌趋同（Beta行情）
- **作用**：决定进攻策略的类型

## 策略映射

| 市场状态 | 配置策略 | 策略特点 |
|----------|----------|----------|
| 熊市 | 低价防御策略 | 防御优先，卡玛比例受限 |
| 牛市 + Beta行情 | [[xi-la-zi-mu-ce-lue-zhuan-zhai|希腊字母策略]] | 赚钱效应好时博取超额 |
| 牛市 + 结构行情 | [[easy-ball-ce-lue|EasyBall Plus]] | 弥补EasyBall在风格分化时的不足 |

## 核心价值

- 解决了单一策略必然存在的失效期问题
- 让三类基础策略"物尽其用"，各取所长
- 将定性的市场判断转化为可量化的指标体系

## 回测表现

从2017年底至2023年初的回测来看，Smart Beta组合能够有效平滑单一策略的回撤期，实现更稳健的增强效果。