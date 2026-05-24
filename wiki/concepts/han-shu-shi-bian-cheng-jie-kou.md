---
type: concept
title: 函数式编程接口
created: 2019-05-19
updated: 2019-05-19
tags: [编程范式, Python, 量化框架, 模块化设计]
related: [ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia, python-bian-cheng-yu-yan]
sources: ["[201905191753]中金固收可转债简易的转债策略测试框架以及python实现方法201905.md"]
---
# 函数式编程接口

## 定义

在量化策略框架的设计中，将选券逻辑（`selMethod`）和加权逻辑（`weightMethod`）作为函数参数传入主框架的编程模式。用户无需修改核心循环代码即可测试不同策略。

## 实现机制

在Python中，函数是一等对象（first-class object），可以直接作为参数传递：

```python
# 判断参数是否为可调用函数
if hasattr(method, '__call__'):
    return method(obj, codes, date)
```

## 在回测框架中的应用

[[ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia|可转债策略回测框架]]中至少有三处应用了函数式编程接口：

1. **`defineCodes`** — 自定义标的范围（如剔除特定品种）
2. **`selectCodes`** — 自定义核心选券策略（如低价、低溢价率）
3. **`getWeight`** — 自定义权重分配方法

## 设计优势

- **复用性：** 核心框架代码无需修改，新策略只需编写选券函数
- **可扩展性：** 用户可以编写任意复杂的选券逻辑作为插件
- **可维护性：** 框架核心与策略逻辑解耦，互不影响

## 最佳实践

这种将策略逻辑"注入"框架的设计模式是量化回测系统的通用最佳实践，类似于事件驱动回测框架中的策略接口设计。它在保持框架稳定性的同时，给予用户最大的灵活性。