---
type: concept
title: 传统Beta因子
created: 2023-04-07
updated: 2023-04-07
tags: [因子投资, CAPM, 系统性风险]
related: [semi-beta-yin-zi, xia-xing-feng-xian-pian-hao]
sources: ["[202304071127]广发金融工程再谈SemiBeta因子高频测算多因子Alpha系列报告之四.md"]
---
# 传统Beta因子

## 定义

传统Beta因子（β）是CAPM模型的核心参数，刻画资产收益率对市场收益的敏感程度。定义为：

β = Cov(Ri, Rm) / Var(Rm)

其中Ri为风险资产收益率，Rm为市场基准收益率。Beta值越高，意味着资产对市场波动的敏感度越大。

## 在A股市场的表现

[[guang-fa-jin-rong-gong-cheng-tuan-dui|广发金融工程团队]]的实证研究表明，传统Beta因子在A股市场难以稳定贡献Alpha收益。以沪深300、中证500、中证800为市场基准，滚动回溯20、60和120个交易日窗口计算各股票的传统Beta，回测结果显示高Beta个股并未带来稳定的超额收益。

## 局限性与改进方向

传统Beta的核心问题在于其**对称性假设**——将市场上涨和下跌时的敏感性等权混合，忽略了投资者更关注[[xia-xing-feng-xian-pian-hao|下行风险]]的非对称偏好。这直接催生了[[semi-beta-yin-zi|SemiBeta因子]]的研究，将传统Beta按市场与个股收益方向拆分为4个子Beta，以更精细地刻画不同市场环境下的风险敞口。

## 理论基础

- Sharpe (1964): CAPM模型
- Treynor (1961): 市场价值与风险关系
- Ross (1976): 套利定价理论