---
type: entity
title: cxOracle
created: 2019-07-29
updated: 2019-07-29
tags: [Python库, 数据库, 工具]
related: [python-bian-cheng-yu-yan, wan-de]
sources: ["[201907291729]中金固收可转债转债基金择时择券能力如何区分及Python实现方法2019.md"]
---
# cxOracle

[[python-bian-cheng-yu-yan|Python]]连接Oracle数据库的扩展模块，用于通过SQL查询从[[wan-de|万得]]底层数据库获取金融数据。

## 在本项目中的角色

在转债基金归因分析的Python代码中，`cxOracle`作为数据获取的底层驱动。通过`mylogin()`函数建立数据库连接（输入服务器地址等信息），再使用`pd.read_sql()`执行SQL查询获取基金净值和指数数据。查询完成后关闭连接。

属于基础设施层面的工具，非核心方法论组件。
