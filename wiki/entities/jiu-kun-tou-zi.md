---
type: entity
title: 九坤投资
created: 2023-02-02
updated: 2023-02-02
tags: [量化私募, Kaggle, 国内量化机构]
related: [kaggle, hua-tai-jin-gong, two-sigma, optiver]
sources: ["[202302020800]华泰金工九坤Kaggle量化大赛有哪些启示.md"]
---
# 九坤投资

## 概述

九坤投资是国内知名量化私募基金，以数据驱动和机器学习方法进行量化投资。2022年1月在[[kaggle|Kaggle]]平台发起量化竞赛，是首个在Kaggle举办量化竞赛的国内私募机构。

## Kaggle量化大赛

- **启动时间**：2022年1月
- **参赛规模**：2893支队伍
- **奖金**：前10名共享10万美元
- **任务**：基于A股匿名特征（300维），预测股票未来短期收益
- **评价指标**：预测收益与真实收益的IC值均值
- **数据量**：训练数据超过18GB
- **数据字段**：time_id（时间）、investment_id（股票）、[f_0:f_299]（300个匿名特征）、target（收益率）

## 意义

该竞赛是贴近实际量化选股场景的监督学习任务，吸引了全球数据科学爱好者参与。[[hua-tai-jin-gong|华泰金工]]从高分队伍方案中提炼出[[jun-zhi-yin-zi|均值因子]]、[[yi-zhi-xing-xiang-guan-xi-shu-ccc|CCC损失]]、[[shi-xu-jiao-cha-yan-zheng|时序交叉验证]]、[[mo-xing-ji-cheng|模型集成]]等改进方向。
