---
type: entity
title: Fscore因子
created: 2023-07-21
updated: 2023-07-21
tags: [基本面因子, 筹码分布, 选股指标]
related: [xing-tai-xue-duo-zhi-biao-ou-he, san-nei-bu-shang-zhang-xia-die-xian, hua-chuang-jin-gong]
sources: ["[202307210905]专题报告K线形态学研究系列之五三内部上涨下跌线.md"]
---
# Fscore因子

## 定义

Fscore是[[hua-chuang-jin-gong|华创金工]]在《双重筹码集中的基本面选股策略》中定义的基本面综合评分因子。在K线形态学研究中，Fscore作为基本面筛选条件与K线形态信号耦合使用。

## 计算方法

- 对全A股按当日特征值排序
- 前1/3标记为3（基本面最优组）
- 后1/3标记为1（基本面最差组）
- 其余标记为0（中间组）

## 在形态学中的应用

在[[san-nei-bu-shang-zhang-xia-die-xian|三内部上涨/下跌线]]研究中，"三内部上涨线 + Fscore=3"的组合策略表现最优：
- 年化收益：5.86%
- 夏普比率：0.64
- 最大回撤：9%
- 回测区间：2016年1月-2023年6月

Fscore=3意味着仅在基本面最优的股票中触发看涨K线形态信号，有效过滤了基本面恶化但短期出现技术反弹的陷阱。

## 详细计算来源

Fscore的具体计算方法详见华创金工报告《双重筹码集中的基本面选股策略》，该报告未包含在本维基已收录的来源中。