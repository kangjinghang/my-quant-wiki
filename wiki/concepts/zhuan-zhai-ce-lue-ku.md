---
type: concept
title: 转债策略库
created: 2020-11-22
updated: 2020-11-22
tags: [可转债, 策略回测, 策略分类]
related: [ke-zhuan-zhai, ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia, bao-hu-xing-zhuan-zhai-ce-lue, jin-gong-xing-zhuan-zhai-ce-lue, jun-heng-xing-zhuan-zhai-ce-lue, zheng-gu-zhi-biao-xing-zhuan-zhai-ce-lue]
sources: ["[202011221425]中金固收可转债是时候选出更好的策略了转债策略库及测试20201122.md"]
---
# 转债策略库

## 定义

转债策略库是[[zhong-jin-gu-shou|中金固收]]于2020年发布的系统性[[ke-zhuan-zhai|可转债]]策略回测框架，对2017年转债扩容以来4大类共75个策略进行了全面测试。

## 四大策略分类

| 策略类型 | 核心指标 | 关键结论 |
|---------|---------|---------|
| [[bao-hu-xing-zhuan-zhai-ce-lue|保护型]] | 价位、YTM、[[zhai-di-yi-jia-lv|债底溢价率]] | 控回撤效果佳，债底溢价率最优 |
| [[jin-gong-xing-zhuan-zhai-ce-lue|进攻型]] | 溢价率 | 样本内收益最优，年化≥23% |
| [[jun-heng-xing-zhuan-zhai-ce-lue|均衡型]] | 价位+溢价率综合排名 | 综合表现最佳，兼顾收益与风控 |
| [[zheng-gu-zhi-biao-xing-zhuan-zhai-ce-lue|正股指标型]] | 估值、盈利、技术、财务 | 估值/盈利几乎无效，技术顺势有效 |

## 总体认知框架

1. **转债指数可跑赢性**：2017年扩容后转债指数容易跑赢（大盘品种弱势），但等权指数并不容易跑赢
2. **策略本质**：效率与产量的权衡——最高效的策略容量低，需依次用低效但高容量策略填充仓位
3. **互补性**：技术、财务类策略虽单项评价不及低溢价或Easy Ball，但与核心策略相关性低，具有补充价值

## 测试方法

使用[[ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia|可转债策略回测框架]]（Python实现），以收益、波动率、最大回撤、夏普比、收益回撤比等维度评价，同时关注策略容量和互补性。

## 局限性

- 所有测试均为样本内（2017-2020），未进行样本外验证
- 75个策略中仅有代表性的被展示，完整策略列表和参数设置未全部公开
- 高效策略容量受限，实际组合需考虑执行成本