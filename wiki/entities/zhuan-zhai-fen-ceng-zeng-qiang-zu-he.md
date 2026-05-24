---
type: entity
title: 转债分层增强组合
created: 2022-08-03
updated: 2022-08-03
tags: [策略产品, 可转债, 风格轮动, 开源金工]
related: [zhuan-zhai-fen-ceng-zu-he-fang-fa, zhuan-zhai-feng-ge-lun-dong, ke-zhuan-zhai, kai-yuan-zheng-quan-jin-gong-tuan-dui]
sources: ["[202208031912]可转债的风格轮动开源金工.md"]
---
# 转债分层增强组合

转债分层增强组合是[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]在[[zhuan-zhai-fen-ceng-zu-he-fang-fa|转债分层组合方法]]基础上，引入[[zhuan-zhai-feng-ge-lun-dong|转债风格轮动]]信号构建的增强型转债组合策略。

## 构造方法

转债分层增强组合基于转债的[[ping-di-yi-jia-lv|平底溢价率]]将转债分为偏股型、平衡型、偏债型三类，在每类中使用不同因子构建优选组合，并通过风格轮动信号进行动态调整：

1. **正常状态**：每月等权持有偏股型、平衡型、偏债型优选组合共30只转债，加入经风格轮动信号调整后的正股估值因子
2. **高波动状态**（市场波动率>20%时）：
   - 不配置偏股型转债
   - 在构建平衡型转债优选组合时，不使用[[zhuan-gu-yi-jia-lv|转股溢价率]]因子（避免倾向选择股性较强的转债）

## 绩效表现

- **年化收益**：24.8%
- **最大回撤**：12.2%
- 相比原[[zhuan-zhai-fen-ceng-zu-he-fang-fa|转债分层组合]]（年化25.6%）牺牲不到1%收益，但显著降低了波动和回撤

## 策略特点

该组合的核心创新在于将[[shi-chang-bo-dong-lv-ze-shi|市场波动率择时]]信号与[[pb-roe-kuang-jia-cheng-chang-jie-zhi-lun-dong|成长/价值轮动信号]]同时应用于转债分层框架，在高波动环境下主动降低股性转债敞口，有效控制了组合的尾部风险。