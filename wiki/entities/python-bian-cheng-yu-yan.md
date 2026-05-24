---
type: entity
title: Python编程语言
created: 2019-05-19
updated: 2019-05-19
tags: [编程语言, 量化工具, Python]
related: [ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia, han-shu-shi-bian-cheng-jie-kou]
sources: ["[201905191753]中金固收可转债简易的转债策略测试框架以及python实现方法201905.md"]
---
# Python编程语言

## 概述

Python是量化投资研究中广泛使用的高级编程语言，在金融工程领域已成为事实上的标准工具语言。本维基收录的多项研究均以Python作为核心实现工具。

## 在可转债策略回测中的应用

[[zhong-jin-gu-shou|中金固收]]团队利用Python构建了[[ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia|可转债策略回测框架]]，核心依赖库包括：

- **numpy** — 数值计算（如权重分配中的`np.ones`）
- **pandas** — 数据处理（DataFrame/Series为核心数据结构）
- **datetime** — 日期处理

## 关键特性

- **函数作为参数传递：** Python支持将函数作为参数传入另一个函数（`hasattr(method, '__call__')`），这是实现[[han-shu-shi-bian-cheng-jie-kou|函数式编程接口]]的基础
- **列表推导式：** `[func(t) for t in ...]` 风格的简洁语法在量化代码中广泛应用
- **可变对象副作用：** 函数可直接修改传入的DataFrame等可变对象，无需显式返回