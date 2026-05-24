---
type: concept
title: Logsig-RNN因子
created: 2023-09-08
updated: 2023-09-08
tags: [选股因子, 深度学习, 高频数据, 周频因子]
related: [logsig-rnn-mo-xing, signature-lu-jing-qian-ming, guo-zheng-2000-zhi-shu, gao-pin-shu-ju-di-pin-yin-zi, cong-ming-qian-yin-zi, apm-yin-zi-mo-xing]
sources: ["[202309081858]基于LogsigRNN的高频数据低频化选股因子机器学习系列之三.md"]
---
# Logsig-RNN因子

## 概述

Logsig-RNN因子是[[dong-bei-zheng-quan-jin-gong-zu|东北金工]]团队基于[[logsig-rnn-mo-xing|Logsig-RNN模型]]从5分钟高频量价数据中提取的周度选股因子。报告构建了三个核心因子，均属于[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频化]]研究范式的高级实例。

## 三大因子

### Sig_week因子
基于[[signature-lu-jing-qian-ming|Signature]]特征 + Lasso回归构建，属于线性模型因子：
- Rank IC: 0.0515
- ICIR: 0.7762

### logsigRNN_week因子
基于[[logsig-rnn-mo-xing|Logsig-RNN]]深度学习模型构建：
- Rank IC: 0.0672
- ICIR: 0.9333
- 多头年化超额: 18.87%（相对Wind全A）
- 多空Sharpe较高，分层表现优异

### logsigRNN_sig_week因子
上述两因子的等权合成因子（相关性仅0.36，互补性强）：
- Rank IC: 0.0716
- ICIR: 1.0628
- 多头年化超额: 19.97%（相对Wind全A）

## 因子特性

### 因子相关性
- logsigRNN_week与Sig_week相关性仅**0.36**，表明两者提取了不同的信息维度
- 与Barra CNE5风格因子相关性均低，略偏流动性、波动率与估值
- 与其他高频因子（如UOIDR）相关性也较低（0.29-0.32）

### 选股域表现
因子效果呈明显的小市值偏好：
- [[guo-zheng-2000-zhi-shu|国证2000]] > 中证1000 > 中证500 > [[hu-shen-300-zhi-shu|沪深300]]
- 可能原因：小市值噪声交易更多，微观结构信息更丰富

### 增强策略
国证2000增强组合中加入深度学习因子后显著提升：
- 超额年化: 14.67%
- 跟踪误差: 4.78%
- Sharpe: 3.07
- 胜率: 66.54%

## 与其他高频因子的对比

| 维度 | Logsig-RNN因子 | [[cong-ming-qian-yin-zi|聪明钱因子]] | [[apm-yin-zi-mo-xing|APM因子]] |
|---|---|---|---|
| 方法论 | 数学特征提取+深度学习 | 分钟级行为识别 | 日内分时收益梯度 |
| 可解释性 | 低（黑箱） | 高（机构行为逻辑） | 中（知情交易理论） |
| ICIR | 1.0628（合成） | 3.74（2.0版） | 约1.6 |
| 适用域 | 小市值最佳 | 全市场有效 | 全市场有效 |
| 因子类型 | 纯量价深度学习 | 高频行为因子 | 高频分时因子 |

## 局限性

1. 深度学习因子的可解释性不足，难以解析具体的经济含义
2. 回测期约5年半，跨市场regime验证有限
3. 截断阶数（4阶）选择的敏感性未充分论证
4. 换手率和交易成本对实际收益的影响未详细讨论