---
type: concept
title: "AIA-Timing策略（主动行业配置-择时框架）"
created: 2023-04-11
updated: 2023-04-11
tags: [行业轮动, 多因子模型, 宏观周期, 量化策略]
related: [mei-lin-zhou-qi-dong-tai-quan-zhong-tiao-zheng, dong-liang-yin-zi-sha-rp-bi-yin-zi, xin-xi-bi-dong-liang-yin-zi, qu-shi-xing-yin-zi-yu-jun-zhi-hui-gui-xing-yin-zi, xing-ye-lun-dong, liao-jing-chi-pei-zhi-tuan-dui]
sources: ["[202304110820]行业轮动何为趋势投资的正确打开方式AIATiming策略中动量因子为何重.md"]
---
# AIA-Timing策略（主动行业配置-择时框架）

## 定义

AIA-Timing（Active Industry Allocation-Timing）是由[[liao-jing-chi-pei-zhi-tuan-dui|国泰君安量化配置研究团队]]构建的"一站式"战术行业配置框架，融合策略、宏观、量化和技术分析的思想，结合中宏观和主被动方法，为投资者提供系统化的行业配置方案。

## 六因子打分体系

行业相对吸引力打分表包含六个中观因子，各行业评分由此六因子得分加权平均得到：

| 因子分类 | 因子名称 | 功能定位 |
|---------|---------|---------|
| 趋势性因子 | 景气度 | 提高组合进攻性 |
| 趋势性因子 | 夏普比（[[dong-liang-yin-zi-sha-rp-bi-yin-zi|动量因子]]） | 提高组合进攻性 |
| 趋势性因子 | 北向资金 | 提高组合进攻性 |
| 均值回归性因子 | 相对估值 | 提高组合安全性 |
| 均值回归性因子 | 拥挤度 | 提高组合安全性 |
| 均值回归性因子 | 产业资本 | 提高组合安全性 |

## 动态权重调整机制

框架核心是[[mei-lin-zhou-qi-dong-tai-quan-zhong-tiao-zheng|美林周期动态权重调整]]：

- **复苏/过热阶段**：采用进攻性权重组合，将关注度全部赋予[[qu-shi-xing-yin-zi-yu-jun-zhi-hui-gui-xing-yin-zi|趋势性因子]]
- **滞胀/衰退阶段**：采用防御性权重组合，更多关注均值回归性因子

目标实现"牛市有弹性、熊市跌不深"的理想状态。

## 趋势性与均值回归性的二分法

详见[[qu-shi-xing-yin-zi-yu-jun-zhi-hui-gui-xing-yin-zi|趋势性因子与均值回归性因子]]。

## 实际应用

AIA-Timing月报自2023年初以来成功把握了TMT板块作为行业配置主线的投资机会。2023年3月起，基于美林周期复苏判断，策略自防御性权重切换至进攻性权重，动量因子获得更多表达机会。

## 风险因素

模型主观性、历史数据有偏、回测时间短、超额均值回归。

## 与其他行业轮动方法论的对比

| 维度 | AIA-Timing（国君配置） | 微观结构范式（开源金工） |
|------|----------------------|------------------------|
| 驱动逻辑 | 宏观周期自上而下 | 市场微观结构自下而上 |
| 因子体系 | 六因子打分+动态权重 | 订单流/大单/聪明钱 |
| 周期判断 | 美林时钟四象限 | 无显式宏观周期划分 |
| 适用场景 | 月频战术配置 | 高频/日频因子选股 |