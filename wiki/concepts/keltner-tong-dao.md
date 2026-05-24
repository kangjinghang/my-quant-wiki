---
type: concept
title: Keltner通道
created: 2022-10-28
updated: 2022-10-28
tags: [通道技术, 技术分析, 间接法]
related: [tong-dao-ji-shu, zhi-jie-fa-yu-jian-jie-fa, bollinger-dai]
sources: ["[202210281436]国君配置通道技术之历史沿革直接法vs间接法通道技术面面观系列之01.md"]
---
# Keltner通道

Keltner通道是1960年由Chester Keltner提出的[[tong-dao-ji-shu|通道技术]]，属于[[zhi-jie-fa-yu-jian-jie-fa|间接法]]通道的早期代表。

## 核心概念

Keltner通道基于两个基础指标构建：

- **典型价格（Typical Price, TP）**：(最高价 + 最低价 + 收盘价) / 3
- **日内极差（Daily Range, DR）**：最高价 - 最低价

## 公式

```
Keltner买线（KBL）= SMA(TP, 10) + SMA(DR, 10)
Keltner卖线（KSL）= SMA(TP, 10) - SMA(DR, 10)
```

KBL和KSL之间的区域即Keltner通道。通道中枢为典型价格的10日移动平均，偏移量为日内极差的10日移动平均。

## 特点

- 中枢使用典型价格（而非收盘价），综合了日内价格信息
- 偏移量使用日内极差（而非标准差），反映了价格波动幅度的直接度量
- 属于间接法通道的早期形态，对后来的[[bollinger-dai|Bollinger带]]等通道技术有启发意义