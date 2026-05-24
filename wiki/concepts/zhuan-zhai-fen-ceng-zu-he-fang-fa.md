---
type: concept
title: 转债分层组合方法
created: 2022-08-03
updated: 2022-08-03
tags: [可转债, 组合构建, 分层方法, 开源金工]
related: [ping-di-yi-jia-lv, zhuan-zhai-feng-ge-lun-dong, zhuan-zhai-fen-ceng-zeng-qiang-zu-he, ke-zhuan-zhai, kai-yuan-zheng-quan-jin-gong-tuan-dui]
sources: ["[202208031912]可转债的风格轮动开源金工.md"]
---
# 转债分层组合方法

转债分层组合方法是[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]提出的[[ke-zhuan-zhai|可转债]]组合构建框架，基于[[ping-di-yi-jia-lv|平底溢价率]]将转债分层后，在每层中使用不同因子构建优选组合。

## 分层逻辑

不同类型转债的期权性质、收益风险特征存在较大差异，因此需要区别对待，适用不同的选券因子。

## 三类转债及其适用因子

| 转债类型 | 适用因子 |
|---------|---------|
| **偏股型** | 理想振幅因子、[[zhuan-gu-yi-jia-lv|转股溢价率]]因子 |
| **平衡型** | [[zhuan-gu-yi-jia-lv|转股溢价率]]因子、振幅差因子 |
| **偏债型** | 振幅差因子、即期收益率因子 |

## 组合类型

### 转债分层组合

每月等权持有偏股型、平衡型、偏债型优选组合共30只转债。截至2022年6月30日，年化收益25.6%。

### 转债分层稳健组合

每月等权持有平衡型、偏债型优选组合共20只转债（不含偏股型）。截至2022年6月30日，年化收益21.4%。

### 转债分层增强组合

在分层组合基础上引入[[zhuan-zhai-feng-ge-lun-dong|风格轮动]]信号进行动态调整：
- 加入经成长/价值轮动信号调整后的正股估值因子
- 高波动时剔除偏股型转债配置，并调整平衡型因子
- 年化收益24.8%，最大回撤12.2%

详见[[zhuan-zhai-fen-ceng-zeng-qiang-zu-he|转债分层增强组合]]。