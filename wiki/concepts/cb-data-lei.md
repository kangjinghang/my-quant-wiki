---
type: concept
title: cb_data类
created: 2022-07-17
updated: 2022-07-17
tags: [可转债, 数据库设计, Python, 面向对象, pandas]
related: [ji-cheng-bian-liang-she-ji, ke-zhuan-zhai, ri-pin-shu-ju-yu-mian-ban-shu-ju-er-fen-fa, shuang-gao-zhuan-zhai-guo-lv, ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia]
sources: ["[202207171421]中金固收可转债转债数据库规范与统计案例Python实践.md"]
---
# cb_data类

`cb_data`是[[zhong-jin-gu-shou|中金固收]]团队设计的转债数据库核心Python类，体现了[[ji-cheng-bian-liang-she-ji|集成变量设计]]理念，将多维度转债数据统一装载于单一对象中，而非散落于多处数据表。

## 架构设计

```python
class cb_data(object):
    def __init__(self):
        self.DB = {}       # 字典，装载各维度数据
        self.loadData()    # 初始化时自动加载数据
```

## 六大核心模块

1. **数据装载（loadData）**：从"参数.xlsx"读取字段配置，批量加载CSV格式的日频DataFrame数据，同时加载静态面板数据
2. **调用重载（__getitem__/__getattr__）**：重载数据引用方式，支持`obj["Close"]`或`obj.Close`直接访问数据表
3. **属性提取（property装饰器）**：提供`date`（最新交易日）、`codes`（全体转债代码）、`codes_active`（当前交易转债代码）的简便访问
4. **数据更新（update/tblUpdate）**：纵向追加新交易日数据，支持[[wan-de|Wind API]]等多种数据接口
5. **新券纳入（insertNewKey）**：横向扩展数据表，纳入新发转债的历史数据
6. **面板数据管理（readPanel/updatePanelData）**：管理评级、条款、行业等不随时间变化的静态数据

## 设计理念

- 数据存储采用CSV + DataFrame格式（非Pickle），便于用Excel查看
- 通过"参数.xlsx"统一管理字段名、终端字段、文件名及默认统计方式
- 预置`matTrading`和`matNormal`两个样本筛选矩阵，解决无交易转债和双高转债的干扰问题

## 与回测框架的关系

`cb_data`类是[[ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia|可转债策略回测框架]]的前置数据基础设施，为策略选券和加权逻辑提供标准化数据接口。两者共同构成[[zhong-jin-gu-shou|中金固收]]可转债Python工具链的核心组件。