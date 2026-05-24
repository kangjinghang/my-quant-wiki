---
type: concept
title: "cb.frameStrategy 2.0（转债量化策略框架2.0）"
created: 2022-11-12
updated: 2022-11-12
tags: [可转债, 回测框架, Python, 中金固收]
related: [ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia, zhong-jin-gu-shou, shi-jian-qu-dong-zhuan-zhai-ce-lve, easy-ball]
sources: ["[202211121445]中金转债事件驱动化学反应与Python实现转债年度展望系列2.md"]
---
# cb.frameStrategy 2.0（转债量化策略框架2.0）

## 定义

[[zhong-jin-gu-shou|中金固收]]团队开发的转债量化策略框架2.0版本，是[[ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia|可转债策略回测框架]]的升级版。本文中各事件策略均以此框架为基础构建，通过将事件信号作为择券参数输入`cb.frameStrategy`进行回测。

## 与前代框架的关系

前代框架（2019年发布）包含初始化、循环调仓和净值计算三大模块，采用[[han-shu-shi-bian-cheng-jie-kou|函数式编程接口]]。2.0版本在此基础上进行了功能扩展和优化，具体增强细节需参考原始报告《转债量化策略框架2.0》。

## 使用方式

各类事件策略的实现方式统一为：将自定义的择券函数（如`strategyRepo`、`strategySEO`）作为参数传入`cb.frameStrategy`，框架自动完成调仓循环和净值计算。这种设计保持了策略逻辑与框架核心的解耦。

## 技术特点

- 数据源：[[wan-de|万得（Wind）]]SQL数据库
- 实现语言：[[python-bian-cheng-yu-yan|Python编程语言]]
- 支持自定义选券函数作为参数传入
- 内置转债存量、正股代码映射等数据接口
