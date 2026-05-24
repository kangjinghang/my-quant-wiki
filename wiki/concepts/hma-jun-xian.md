---
type: concept
title: HMA均线
created: 2023-05-22
updated: 2023-05-22
tags: [技术指标, 移动平均线, 信号平滑]
related: [duo-kong-xing-tai-bi-lv-jian-dao-cha, tui-bo-zhu-lan-mo-xing, gao-ling-min-du-yi-dong-ping-jun-xian]
sources: ["[202305220958]专题报告形态学研究之二如何利用形态信号进行市场择时.md"]
---
# HMA均线

## 定义

HMA（Hull Moving Average）是一种高灵敏度移动平均线算法，用于平滑[[duo-kong-xing-tai-bi-lv-jian-dao-cha|多空形态比率剪刀差]]和涨跌停比率剪刀差等波动剧烈的原始指标，消除噪音后提取趋势信号。

## 在华创金工择时体系中的应用

HMA均线是华创金工多个择时模型共用的核心平滑工具：

- [[tui-bo-zhu-lan-mo-xing|推波助澜模型]]系列：对涨跌停比率剪刀差进行HMA平滑
- [[duo-kong-xing-tai-bi-lv-jian-dao-cha|多空形态比率剪刀差]]：对形态比率剪刀差进行30日HMA平滑
- 特征龙虎榜机构模型：同样使用HMA的30日均线进行短期平滑

## 参数选择

- 常用参数：N = 30
- 鲁棒性验证：参数在20至40之间遍历，策略表现稳健，N=30仅为次优参数
- 不同模型（涨跌停剪刀差、形态比率剪刀差、龙虎榜机构模型）统一采用30日参数，体现了参数选择的系统一致性

## 与其他移动平均线的关系

Wiki中已收录的[[gao-ling-min-du-yi-dong-ping-jun-xian|高灵敏度移动平均线（AMA）]]同为灵敏度优于传统SMA的均线算法。HMA与AMA在功能定位上类似——提供比传统均线更灵敏的信号响应——但具体算法实现可能不同。