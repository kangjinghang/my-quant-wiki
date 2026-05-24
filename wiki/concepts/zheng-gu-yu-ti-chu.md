---
type: concept
title: 正股预剔除
created: 2023-08-13
updated: 2023-08-13
tags: [可转债, 数据清洗, K线形态, 动量因子, 中金固收]
related: [easyball-plus-ce-lue, dong-liang-yin-zi-zhuan-zhai, ke-zhuan-zhai]
sources: ["[202308131428]中金固收可转债详解进阶策略希腊字母与EasyBallPlus.md"]
---
# 正股预剔除

## 定义

正股预剔除是[[easyball-plus-ce-lue|EasyBall Plus]]策略的第一步，旨在排除K线出现非自然几何特征（如异常操纵痕迹）的正股，避免[[dong-liang-yin-zi-zhuan-zhai|动量因子]]信号失真。

## 背景

可转债正股中存在部分品种的K线出现自然交易下很少见的几何特征，此时：

- 动量指标不再是对趋势的良好代表
- 动量信号具备很高的欺骗性
- 若不剔除，将污染后续的动量筛选结果

## 实现方式

中金固收在《关于转债正股的"体检"》报告中详细阐述了预剔除方法，核心是识别正股K线中的异常几何特征。在代码实现中通过`st.selByWird()`函数完成：

```python
def easyball_plus(obj, codes, date, tempCodes, dfAssetBook):
    # 第一步：预剔除
    tempCodes = st.selByWird(obj, codes, date, tempCodes, dfAsset)
    # 后续步骤...
```

## 策略位置

在EasyBall Plus的三步构建流程中，正股预剔除是最前置的步骤：

1. **正股预剔除**（本概念）
2. EasyBall粗筛
3. 动量因子筛选

## 方法论意义

正股预剔除体现了量化策略中"数据质量优于模型复杂度"的理念——在应用因子之前先清理数据中的异常样本，确保因子信号的可信度。这一步骤虽然不直接产生Alpha，但保障了整个策略链条的可靠性。