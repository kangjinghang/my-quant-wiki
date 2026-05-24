---
type: concept
title: 下跌能量模型
created: 2022-07-28
updated: 2022-07-28
tags: [量化择时, 量化模型, 市场择时]
related: [ji-liang-wei-he-luo-ji-xiu-bian-ze-shi-ti-xi, dong-tai-gu-zhi-bu-lin-dai-mo-xing, qia-timing-mo-xing]
sources: ["[202207281726]国君配置当量化行业配置插上择时的翅膀国君配置QIATiming模拟策略介.md"]
---
# 下跌能量模型

国泰君安量化配置团队自主研发的量化择时"黑科技"模型之一，用于判断市场是否可能出现大幅回调。

## 核心原理

利用指数曲线的"连边"（连续边缘/边界特征），通过计算上涨能量的蓄积程度来判断是否可能出现大幅回调。当上涨能量蓄积达到一定程度时，模型认为市场面临阶段性顶部风险。

## 功能特点

- 可以有效判断主要指数的阶段性顶部
- 作为[[ji-liang-wei-he-luo-ji-xiu-bian-ze-shi-ti-xi|"计量为核，逻辑修边"择时体系]]的核心量化工具之一
- 与[[dong-tai-gu-zhi-bu-lin-dai-mo-xing|动态估值布林带模型]]互补使用

## 局限性

- 具体算法细节未公开，"连边"的数学定义和能量计算方法未披露
- 作为"黑科技"模型，外部研究者难以独立验证其有效性
- 在[[qia-timing-mo-xing|QIA-Timing]]的7个月运行期内，择时增量仅2.28%，该模型的独立贡献难以评估