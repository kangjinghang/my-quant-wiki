---
type: concept
title: 赫芬达尔指数（HHI）
created: 2024-11-06
updated: 2024-11-06
tags: [行业集中度, 行业轮动, 基本面指标]
related: [hang-ye-dong-liang-yin-zi-qi-xian-jie-gou, xing-ye-lun-dong]
sources: ["[202411061735]中银行业轮动系列专题九长期反转中期动量低拥挤行业轮动策略中银金工.md"]
---

# 赫芬达尔指数（HHI）

## 定义

赫芬达尔指数（Herfindahl Index，简称HHI）是衡量行业集中度的经典指标。在[[zhong-yin-jin-rong-gong-cheng-tuan-dui|中银金工]]的研究中，该指数基于行业内各公司归母净利润TTM份额的平方和计算：

$$HHI_i = \sum_{m=1}^{M} \left(\frac{net\_sales_{mit}}{\sum_{m=1}^{M} net\_sales_{mit}}\right)^2$$

其中 $net\_sales_{mit}$ 为属于行业 $i$ 的公司 $m$ 在截止时间 $t$ 近一年归母净利润TTM金额。

## 指标含义

- **HHI越高**：行业内部竞争越小，龙头垄断效应越强
- **HHI越低**：行业内部公司竞争越剧烈，内卷严重

## 在行业轮动中的应用

中银金工创新性地将HHI指数用于解释[[hang-ye-dong-liang-yin-zi-qi-xian-jie-gou|行业动量因子期限结构]]中动量向反转切换的内在机制：

1. **动量组（过去超额收益行业）**：3年内HHI持续下行，反映行业持续内卷、头部效应变弱；3年后HHI走平，竞争达白热化极点
2. **反转组（过去跑输行业）**：HHI持续上行，反映行业持续出清、龙头效应凸显；3.5年后达到相对稳定，基本面显著改善

这一发现借鉴了Graham Bornholt等（2015）对美国行业长期反转效应成因的研究思路。

## 经济学意义

HHI指数将行业竞争格局的演变与资产价格行为联系起来：行业从内卷（低HHI）到出清（高HHI）的周期性过程，是理解行业长期反转效应的核心机制。
