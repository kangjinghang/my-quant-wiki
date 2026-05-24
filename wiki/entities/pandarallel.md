---
type: entity
title: Pandarallel
created: 2024-04-16
updated: 2024-04-16
tags: [CPU并行, Python库, Pandas, 多进程]
related: [duo-jin-cheng, python-bian-cheng-yu-yan, bing-xing-ji-suan]
sources: ["[202404161705]专题报告并行计算在金融上的应用.md"]
---
# Pandarallel

**Pandarallel**是一个[[python-bian-cheng-yu-yan|Python]]库，为Pandas常见API提供多进程加速支持，使DataFrame操作能够自动利用多核CPU进行[[duo-jin-cheng|多进程]]并行计算。

## 功能特点

- 对Pandas常用API提供透明的并行化支持
- 支持的操作包括：`map`、`apply`、`applymap`、`groupby`等常见数据处理操作
- 使用简单，仅需将Pandas方法替换为Pandarallel对应方法即可

## 使用场景

适用于CPU多核环境下的中等规模数据处理加速。华创金工报告使用Pandarallel作为CPU并行计算的演示工具，在12代英特尔酷睿i7上测试了不同进程数对计算效率的影响，验证了[[jin-cheng-shu-san-jie-duan-xiao-ying|进程数三阶段效应]]。