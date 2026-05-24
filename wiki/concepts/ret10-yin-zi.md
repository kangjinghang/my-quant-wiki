---
type: concept
title: Ret10因子
created: 2024-02-24
updated: 2024-02-24
tags: [行业轮动, 动量效应, 短期涨跌幅, 开源金工]
related: [hang-ye-dong-li-xue-zhou-pin-yin-zi, long-tou-gu-mo-xing, xing-ye-lun-dong, yue-pin-dong-liang-de-zhou-du-chai-jie-kuang-jia]
sources: ["[202402241020]行业动力学的周频应用开源金工.md"]
---
# Ret10因子

## 定义

**Ret10因子**即行业10日涨跌幅因子，是各回看周期短期涨跌幅因子中周频动量效应最强的因子。在[[hang-ye-dong-li-xue-zhou-pin-yin-zi|行业动力学周频因子]]的设计中，Ret10因子替代[[long-tou-gu-mo-xing|龙头股因子]]作为周频动量信号。

## 周频表现

用于周频行业轮动时：

- **RankIC**：4.31%
- **RankICIR**：1.00
- **三分组年化多空收益率**：12.75%
- **年化多头超额**：6.50%
- 首周RankIC（4.31%）远高于龙头股因子（1.99%），是周频动量信号的更优选择

## 周度预测结构

通过[[yue-pin-dong-liang-de-zhou-du-chai-jie-kuang-jia|月频动量的周度拆解框架]]分析：

- 全区间内，Ret10因子在未来四周的动量效应逐渐衰减，主要集中在前两周
- 2021年6月后，各周动量效应均出现衰退，但回撤节奏不一致：
  - 第三、四周的动量效应率先于2021年6月后回调
  - 第二周的动量效应直到2022年9月后才开始持续回撤
  - 第一周的动量效应直到2023年6月后才开始持续回撤

## 回撤特征

Ret10因子的首周动量效应持续回调通常发生在市场由上行转为下行的阶段——市场前期强势板块在阶段性见顶后容易出现短期大幅涨跌，表现为周频动量效应的大幅回调。2021年以来的"抱团"瓦解是典型的触发场景。

## 在周频因子中的角色

Ret10因子与[[zhang-die-ting-zhi-hou-yin-zi|涨跌停滞后因子]]结合形成[[hang-ye-dong-li-xue-zhou-pin-yin-zi|行业动力学周频因子]]。在Ret10因子发生回撤的市场阶段（"抱团"瓦解），涨跌停滞后因子能起到较好的对冲补足效果。
