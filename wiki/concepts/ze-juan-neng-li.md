---
type: concept
title: 择券能力
created: 2019-07-29
updated: 2019-07-29
tags: [基金评价, 归因分析, 择券, Alpha]
related: [cl-gui-yin-mo-xing, ze-shi-neng-li, zhuan-zhai-ji-jin-gui-yin-fen-xi]
sources: ["[201907291729]中金固收可转债转债基金择时择券能力如何区分及Python实现方法2019.md"]
---
# 择券能力

## 定义

择券能力（又称选券能力或Alpha）是指基金超越系统性风险暴露的超额收益能力，即通过个券选择获得超越市场平均回报的能力。在[[cl-gui-yin-mo-xing|CL模型]]中，以回归截距项Alpha来衡量。

## 量化衡量

在CL模型框架下：

- **Alpha显著大于0**：可以认为基金具有择券效果，能在控制系统性风险的同时获取超额收益
- Alpha需结合β2综合评判——高Beta环境下的Alpha与低Beta环境下的Alpha意义不同
- 报告中的类比："25分45%命中率和5分60%命中率相比，还是前者更强一些"

## 注意事项

- Alpha与Beta无法完全分离——部分品种天然具有超大Beta（券商转债、低溢价银行转债、周期转债），其超额收益可能被错误归因
- 低估值品种的不对称性（跌无可跌、涨无溢价压制）可能以择券形式产出择时效果
- 择券与[[ze-shi-neng-li|择时能力]]难以兼顾
