---
type: concept
title: 大单净流入因子
created: 2023-03-17
updated: 2023-03-17
tags: [资金流向, Alpha因子, 大单, 总量单因子]
related: [zi-jin-liu-xiang-yin-zi-ti-xi, jing-liu-ru-jue-dui-zhi-biao-zhun-hua, fan-zhuan-yin-zi-de-wei-guan-jie-gou, zhu-dong-mai-mai-yin-zi]
sources: ["[202303171030]光大金工资金流向数据中的Alpha因子梳理与回测之二.md"]
---
# 大单净流入因子

总量单类核心因子，衡量大单（20万—100万元）资金净流入程度。计算公式为：大单净流入 = （大单流入金额 - 大单流出金额）/ |净流入绝对值|。

## 因子表现

- [[liu-dong-xing-1500|流动性1500]]周RankIC：3.75%
- 正向因子：大单净流入越高的股票未来收益越好
- 经[[jing-liu-ru-jue-dui-zhi-biao-zhun-hua|净流入绝对值标准化]]后效果最优

## 经济学含义

大单（20万—100万元）被视为机构投资者交易的代理变量。大单净流入为正意味着机构资金正在流入该股票，具有正向预测能力。这一发现与[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]在[[fan-zhuan-yin-zi-de-wei-guan-jie-gou|反转因子的微观结构]]中的发现一致——大单成交包含预测性信息。

## 值得注意的对比

超大单（>100万元）理论上是最大规模的机构交易，但反而贡献负向Alpha且覆盖度低。大单（20万—100万元）才是正向Alpha的核心来源。这一现象的经济学机制尚待进一步研究。

## 增强版本

动量调整大单净流入因子结合动量信号对大单净流入进行调整，在流动性1500中周RankIC达4.32%，为全部推荐因子中表现最优。