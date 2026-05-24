---
type: concept
title: 市场微观结构
created: 2020-02-05
updated: 2020-02-05
tags: [市场微观结构, 高频数据, 量化投资, Alpha因子]
related: [vcvar-yin-zi, fan-zhuan-yin-zi-de-wei-guan-jie-gou, zhu-bi-cheng-jiao-jin-e-fen-bu, di-bo-dong-yi-xiang]
sources: ["[202002051500]方正金工市场微观结构剖析系列之一分钟线的尾部特征.md"]
---
# 市场微观结构

市场微观结构（Market Microstructure）是研究金融资产交易机制及价格形成过程与原因的学科领域。相较于传统低频量价数据，微观结构分析提供数量级提升的信息量，可从价量的分布特征、相关性等维度挖掘新的Alpha来源。

## 核心特征

- **数据频率更高**：从日线提升至分钟线甚至逐笔数据，计算与回测样本大幅增加
- **与传统因子相关性更低**：微观结构因子主要反映日内交易行为模式，与传统动量/反转类因子形成互补
- **噪声处理是关键挑战**：高频数据中成交稀疏时段的噪声必须妥善处理

## 维基收录的两条研究路线

1. **分钟线数据路线**（[[fang-zheng-jin-gong|方正金工]]）：从日内分钟收益率序列的尾部特征切入，利用[[cvar-mo-xing|CVaR模型]]研究[[di-bo-dong-yi-xiang|低波动异象]]，核心产出为[[vcvar-yin-zi|VCVaR因子]]
2. **逐笔成交数据路线**（[[kai-yuan-zheng-quan-jin-gong|开源证券金融工程团队]]）：从逐笔成交金额分布切入，研究[[fan-zhuan-yin-zi-de-wei-guan-jie-gou|反转因子的微观结构]]，核心发现为[[zhu-bi-cheng-jiao-jin-e-fen-bu|大单成交是反转之力的微观来源]]

## 共同主题

两条路线均关注微观层面的**成交量/成交金额特征**对因子效果的影响，均认为低频数据的信息挖掘已接近瓶颈，高频微观结构数据是Alpha的新来源。