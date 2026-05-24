---
type: concept
title: 下行风险偏好
created: 2023-04-07
updated: 2023-04-07
tags: [行为金融, 前景理论, 风险偏好, 因子投资]
related: [semi-beta-yin-zi, chuan-tong-beta-yin-zi]
sources: ["[202304071127]广发金融工程再谈SemiBeta因子高频测算多因子Alpha系列报告之四.md"]
---
# 下行风险偏好

## 定义

下行风险偏好是指投资者对资产下跌风险的厌恶程度高于对同等幅度上涨风险的喜爱程度的非对称心理特征。该概念源自Kahneman和Tversky（1979）的前景理论（Prospect Theory），是[[semi-beta-yin-zi|SemiBeta因子]]的核心理论基石。

## 在因子投资中的意义

传统CAPM模型假设投资者对上行风险和下行风险对称看待，因此单一的Beta因子足以刻画资产的系统性风险。但若投资者更在意[[xia-xing-feng-xian-pian-hao|下行风险]]，则将Beta拆分为不同市场状态下的子Beta就具有经济学意义：

- **低下行Beta的资产**（市场下跌时跌幅小甚至上涨）提供隐性的"下跌保险"，投资者愿意接受较低预期收益
- **高下行Beta的资产**（市场下跌时跌幅更大）要求更高的风险溢价补偿

这一逻辑正是[[semi-beta-yin-zi|SemiBeta因子]]将传统Beta按市场涨跌方向拆分为4个子Beta的理论出发点。早期研究者包括Markowitz（1959）、Hogan和Warren（1972, 1974）均指出传统Beta的假设过于简单化。

## 理论演进

| 贡献者 | 年份 | 核心观点 |
|--------|------|---------|
| Markowitz | 1959 | 提出半方差（semivariance）作为下行风险度量 |
| Hogan & Warren | 1972/1974 | 发展基于半方差的有效边界模型 |
| Kahneman & Tversky | 1979 | 前景理论揭示损失厌恶的非对称偏好 |
| Bollerslev, Patton & Quaedvlieg | 2021 | 提出Realized SemiBeta，实证拆分"好的"和"坏的"下行风险 |