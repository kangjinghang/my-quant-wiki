---
type: concept
title: 均线发散程度（Ratio指标）
created: 2024-05-27
updated: 2024-05-27
tags: [技术指标, 均线, 趋势判断]
related: [yin-zi-hua-san-zhong-lv-wang, bo-dong-lv-jiao-yi-luo-ji-de-xing-ye-lun-dong]
sources: ["[202405271424]基于波动率交易逻辑的行业轮动.md"]
---
# 均线发散程度（Ratio指标）

在[[yin-zi-hua-san-zhong-lv-wang|因子化三重滤网系统]]中用于衡量行业指数均线发散程度的技术信号。

## 计算方法

以日线为例，通过短中长期EMA两两比值之和衡量均线发散：

```
ratio = EMA_5 / EMA_10 + EMA_10 / EMA_20
```

不同时间层级使用不同参数：
- **周线**：EMA(4, 12, 26)
- **日线**：EMA(5, 10, 20)
- **30分钟线**：EMA(8, 24, 30)

## 解读

- Ratio值越大，短期均线相对长期均线的偏离越大，趋势越强
- Ratio值接近2时，短中长期均线趋近粘合，趋势不明显
- 在[[bo-dong-lv-jiao-yi-luo-ji-de-xing-ye-lun-dong|波动率交易逻辑的行业轮动]]中，根据不同象限对Ratio指标进行正序或逆序排列，配合其他信号进行行业选择