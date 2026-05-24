---
type: concept
title: 百周波动率
created: 2023-05-14
updated: 2023-05-14
tags: [波动率, 技术指标, 可转债]
related: [shi-chang-yin-su-tui-shi-gai-lv-mo-xing, be-delisted-han-shu, ke-zhuan-zhai]
sources: ["[202305141501]中金固收可转债退市风险模型与策略的Python实践.md"]
---
# 百周波动率

## 定义

百周波动率是取过去100周周回报标准差乘以√50进行年化处理得到的波动率指标。该指标是[[shi-chang-yin-su-tui-shi-gai-lv-mo-xing|市场因素退市概率模型]]的核心输入参数之一。

## 计算方法

```python
def 指定日期百周波动率(dfWeekly, date):
    srs = dfWeekly.loc[:date].tail(100).std() * np.sqrt(50)
    srs.name = '波动率'
    return srs
```

- 取截止指定日期前最近100周的周回报数据
- 计算标准差
- 乘以√50（一年约50个交易周）进行年化

## 设计考量

选择自行计算而非直接从数据终端提取2年历史波动率，原因是很多转债正股上市未满2年，直接提取会出现大量空缺。通过自建周回报数据表并取最近100周的方式，兼顾了数据完整性与波动率估计的合理性。

## 数据获取

周回报数据通过[[wan-de|万得（Wind）]]的SQL接口从`winddf.ashareweeklyyield`表获取，字段为`s_wq_pctchange`，覆盖过去2年的周频数据以确保障100周的有效窗口。