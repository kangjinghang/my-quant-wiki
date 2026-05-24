---
type: concept
title: 敏捷套利者
created: 2023-10-09
updated: 2023-10-09
tags: [套利者, 做市商, 流动性供给, 微观结构]
related: [yi-zhi-xing-tao-li-zhe-kuang-jia, chi-huan-tao-li-zhe, pie-zhi-feng-xian, bao-jia-ding-dan-que-kou-rmoi, liu-dong-xing-bu-chang]
sources: ["[202310091059]国君配置金工日夜收益差的形成机制学术纵横系列之五十二.md"]
---
# 敏捷套利者

## 定义

[[yi-zhi-xing-tao-li-zhe-kuang-jia|异质性套利者框架]]中的一类套利者，通常为做市商等具有信息优势和技术优势的市场参与者。敏捷套利者对新信息首先作出反应，主导开盘时段的流动性供给，并因高持仓成本要求高额流动性补偿。

## 核心特征

- **信息优势：** 可率先看到实时订单数据等市场信息
- **高持仓成本：** 以最少持仓获得最高收益为目标，持有股票对其而言成本较高
- **流动性供给方式：** 在开盘时段吸收订单、提供流动性，但通过抬高价格偏差获取补偿
- **交易行为模式：** 开盘时吸收买入订单建立头寸，开盘后逐步通过买入订单平仓

## 在日夜收益差形成中的角色

1. 接近开盘时，未被定价的私人信息产生[[bao-jia-ding-dan-que-kou-rmoi|报价订单缺口]]
2. 敏捷套利者利用信息优势率先入场提供流动性
3. 由于[[chi-huan-tao-li-zhe|迟缓套利者]]受[[pie-zhi-feng-xian|撇脂风险]]阻碍无法参与，敏捷套利者实质垄断开盘流动性供给
4. 敏捷套利者利用垄断地位将价格推离有效区间，收取[[liu-dong-xing-bu-chang|流动性补偿]]
5. 这构成隔夜收益的主要来源

## 度量方式

敏捷套利者的流动性供给以[[bao-jia-ding-dan-que-kou-rmoi|RMOI（报价订单缺口）]]作为代理变量，通过Boehmer et al. (2012)算法计算，RMOI约占总订单缺口（OI）的四分之一至三分之一。