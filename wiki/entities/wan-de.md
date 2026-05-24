---
type: entity
title: 万得（Wind）
created: 2019-07-29
updated: 2019-07-29
tags: [数据终端, 金融数据, 工具]
related: [python-bian-cheng-yu-yan, cxoracle]
sources: ["[201907291729]中金固收可转债转债基金择时择券能力如何区分及Python实现方法2019.md"]
---
# 万得（Wind）

中国金融数据终端服务商，提供涵盖股票、债券、基金、指数等全市场数据。在量化研究中作为核心数据源使用。

## 在本项目中的角色

在[[zhong-jin-gu-shou|中金固收]]的转债基金归因分析中，万得提供两种数据接入方式：

1. **SQL数据库**：通过底层数据库直接查询万得数据表（如`winddf.chinamutualfundnava`、`winddf.aindexeodprices`等），使用[[cxoracle|cxOracle]]驱动连接
2. **Python API**：通过`w.wsd()`等接口直接获取基金调整后净值、指数收盘价等数据

报告中的代码同时支持两种数据获取方式，通过`method`参数切换（`'sql'`或`'api'`）。
