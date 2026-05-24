---
type: concept
title: 骑乘收益
created: 2023-12-07
updated: 2023-12-07
tags: [债券, 收益拆解, 期限结构]
related: [jiu-qi-sun-yi-yu-tu-xing-pian-cha, zhai-quan-yu-qi-shou-yi-kuang-jia, antti-ilmanen]
sources: ["[202312071646]债券预期收益框架与久期择时策略开源金工.md"]
---
# 骑乘收益

## 定义

骑乘收益（Roll-down Return）是指假设即期收益率曲线不变动时，仅因债券剩余期限缩短、沿收益率曲线"向下滚动"而自然获得的收益。

## 理论来源

基于[[antti-ilmanen|Antti Ilmanen]]在《Understanding the Yield Curve》中提出的持有期收益率三分拆解框架，零息债券的持有期收益可分解为：

1. **骑乘收益**（已知、确定性部分）
2. [[jiu-qi-sun-yi-yu-tu-xing-pian-cha|久期损益]]（需预测的资本利得部分）
3. [[jiu-qi-sun-yi-yu-tu-xing-pian-cha|凸性偏差]]（类期权价值部分）

## 核心特征

- **可计算性**：骑乘收益在当前时刻完全已知，不涉及任何预测
- **期限差异**：在正常上凸的收益率曲线环境下，短债的骑乘收益占比远高于长债
- **波动性**：骑乘收益部分几乎无波动，是短债收益的主要来源

## 在债券预期收益框架中的角色

在[[zhai-quan-yu-qi-shou-yi-kuang-jia|债券预期收益框架]]中，预期持有期收益 = 已知骑乘收益 + 预测的曲线变动收益。短债收益以骑乘收益为主（低波动），长债收益以[[jiu-qi-sun-yi-yu-tu-xing-pian-cha|资本利得]]为主（高波动），这一差异使得长短债轮动的核心在于预测即期曲线变动。