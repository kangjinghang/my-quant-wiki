---
type: concept
title: 多头排列占比
created: 2024-05-27
updated: 2024-05-27
tags: [技术指标, 均线, 多头趋势]
related: [yin-zi-hua-san-zhong-lv-wang, bo-dong-lv-jiao-yi-luo-ji-de-xing-ye-lun-dong]
sources: ["[202405271424]基于波动率交易逻辑的行业轮动.md"]
---
# 多头排列占比

在[[yin-zi-hua-san-zhong-lv-wang|因子化三重滤网系统]]中作为底层（个股层）信号的指标，衡量行业成分股中满足多头排列条件的个股比例。

## 定义

多头排列指EMA短期 > EMA中期 > EMA长期，即短期均线位于中期均线之上、中期均线位于长期均线之上，反映上升趋势。

多头排列占比 = 行业成分股中满足EMA_5 > EMA_10 > EMA_20的个股数量 / 行业成分股总数

## 在轮动框架中的应用

在[[bo-dong-lv-jiao-yi-luo-ji-de-xing-ye-lun-dong|波动率交易逻辑的行业轮动]]中：
- 作为底层信号辅助判断行业整体趋势健康度
- 与中层的[[jun-xian-fa-san-cheng-du|均线发散程度]]配合，检测空间层面是否出现背离
- 根据不同象限进行正序或逆序排列