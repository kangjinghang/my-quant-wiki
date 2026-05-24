---
type: concept
title: 大成交量时段采样因子
created: 2021-09-02
updated: 2021-09-02
tags: [高频因子, 大单成交, 特定时段, 因子增强]
related: [gao-pin-jia-liang-shu-ju-yin-zi-hua-fang-fa, fan-zhuan-yin-zi-de-wei-guan-jie-gou, zhu-dong-mai-mai-yin-zi]
sources: ["[202109021452]广发金融工程精选量化研究系列之二高频价量数据的因子化方法.md"]
---
# 大成交量时段采样因子

## 定义

大成交量时段采样因子是指在构建高频因子时，仅使用分钟成交量排名前1/3的"大成交量"对应时刻的价量信息，而非使用全日所有分钟数据。该方法的核心假设是大单成交蕴含更多知情交易信息。

## 构建方法

1. 将个股每个交易日的分钟成交量时间序列按成交量大小排序
2. 将分钟成交量排名前1/3的成交量定义为"大成交量"
3. 仅提取大成交量对应时刻的股价和成交量信息
4. 基于这些筛选后的数据计算因子（已实现偏度、价量相关性等）

## 因子增强效果

[[guang-fa-jin-rong-gong-cheng-tuan-dui|广发金融工程团队]]的实证表明，大成交量衍生因子的ICIR普遍优于对应的全部时段因子：

| 因子对比 | 全时段ICIR | 大成交量ICIR | 提升 |
|---------|-----------|-------------|------|
| real_skew vs real_skewlarge | 5.05 | 5.44 | +0.39 |
| corr_VP vs corr_VPlarge | 4.74 | 5.38 | +0.64 |
| corr_VRlag vs corr_VRlaglarge | 3.76 | 4.04 | +0.28 |

多空收益方面，`corr_VPlarge`（49.82%）略优于`corr_VP`（47.57%），`real_skewlarge`（27.73%）略低于`real_skew`（29.27%），但大成交量因子的IC胜率普遍更高。

## 理论联系

该发现与[[fan-zhuan-yin-zi-de-wei-guan-jie-gou|反转因子的微观结构]]中开源金工的核心结论——"大单成交是反转之力的微观来源"——形成跨团队的实证呼应。两个独立研究团队分别从不同角度验证了"大单蕴含更多信息"的市场微观结构规律。

与[[zhu-dong-mai-mai-yin-zi|主动买卖因子]]中的"上涨看大中单、下跌看小单"发现也存在关联——均指向大单成交包含更丰富的知情交易者信息。

## 局限性

- 大成交量因子同样存在[[zheng-alpha-yu-fu-alpha-bu-dui-chen-xing|正Alpha与负Alpha不对称性]]问题
- 中性化后选股能力略有下降，但降幅小于`Amihud_illiq`
- 近年来表现同样面临衰减压力