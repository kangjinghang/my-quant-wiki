---
type: concept
title: "TCA（交易成本分析）"
created: 2021-11-11
updated: 2021-11-11
tags: [TCA, 算法交易, 绩效评价, 交易成本]
related: [suan-fa-jiao-yi, short-alpha, ri-nei-jiao-yi-t0, zhang-hong-qing]
sources: ["[202111111321]张红庆高频交易成交数据的挖掘与基于机器学习的策略优化.md"]
---
# TCA（交易成本分析）

## 定义

TCA（Transaction Cost Analysis，交易成本分析）是评估[[suan-fa-jiao-yi|算法交易]]执行质量的分析框架。与日内交易使用的KPA（Key Performance Analysis）不同，TCA聚焦于母单拆分后的执行效率评估。

## 双维度评价体系

[[zhang-hong-qing|张红庆]]提出TCA应从两个维度出发，纠正了过去仅关注子单冲击成本的片面认识：

### 维度一：子单冲击成本

- 衡量母单拆分为n个子单后的成交价格偏离
- 以本方一和对手一的成交占比来衡量
- 实际上各月之间变化不大

### 维度二：权重+方向的Decision Making正确率

- **核心维度**：子单放置的weight是否合理才是算法TCA最核心的东西
- 即使吃了对手一、对手二，但若抓住了一波上涨趋势，TCA仍可表现优异
- 正确率需**加权计算**——每次Decision Making时交易的量不同，类似考试中"选择题1分、计算题10分"的权重差异

## 实盘验证

[[zhang-hong-qing|张红庆]]展示了4-8月实盘TCA拆解数据：
- 7月和8月TCA为负值，但子单冲击成本基本没变化
- 真正原因是委托权重动态调整的正确率从4月的60%下降到8月的50%
- 这一发现验证了"正确率是TCA核心"的论断