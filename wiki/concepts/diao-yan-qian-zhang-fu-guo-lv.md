---
type: concept
title: 调研前涨幅过滤
created: 2022-10-25
updated: 2022-10-25
tags: [量化因子, 反转效应, 调研, 风险控制]
related: [ji-gou-diao-yan-xuan-gu-ce-lue, fen-xi-shi-tui-jian-fan-zhuan-xiao-ying, gong-mu-diao-yan-xuan-gu-ce-lue, si-mu-diao-yan-gen-zong-ce-lue]
sources: ["[202210251624]光大金工机构调研火热如何提炼超额收益量化选股系列报告之八.md"]
---
# 调研前涨幅过滤

在机构调研选股策略中，以调研前60个交易日股票相对于[[zhong-zheng-800-zhi-shu|中证800]]涨跌幅剔除前期涨幅过高股票的风险过滤机制。由[[guang-da-jin-gong|光大金工]]于2022年提出。

## 核心发现

机构偏好调研前期涨幅较高的股票，但这些股票调研后表现反而较差：

- 按调研前60日相对中证800涨跌幅将股票分为低涨幅、中涨幅和高涨幅三组
- 调研后60日平均累计超额净值：低涨幅组 >> 中涨幅组 >> 高涨幅组
- 三组超额净值呈现明显的单调递减关系

## 机制解释

- 机构倾向于调研近期表现强劲的"热门股"
- 但前期涨幅过高的股票已充分反映利好，后续超额收益空间有限
- 这一现象与[[fen-xi-shi-tui-jian-fan-zhuan-xiao-ying|分析师推荐反转效应]]高度呼应——分析师推荐后前期涨幅越高的股票，推荐后表现越差

## 策略应用

- [[gong-mu-diao-yan-xuan-gu-ce-lue|公募调研选股策略]]：剔除调研前60日相对中证800涨幅最高的40%股票
- [[si-mu-diao-yan-gen-zong-ce-lue|私募调研跟踪策略]]：剔除涨幅最高的20%股票（私募样本较少，剔除比例相应降低）

## 参数敏感性

[[can-shu-min-gan-xing-fen-xi|参数敏感性分析]]显示：
- 计算前N个交易日涨跌幅：N=60时策略表现最佳
- 剔除比例M：公募策略在30%-50%时表现最佳，私募策略在20%时最佳