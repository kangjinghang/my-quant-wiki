---
type: entity
title: 开源金工因子库
created: 2020-05-29
updated: 2020-05-29
tags: [因子库, 数据集, 开源金工, 量化投资]
related: [kai-yuan-zheng-quan-jin-gong-tuan-dui, zhi-shu-zeng-qiang-ce-lue, cong-ming-qian-yin-zi, fan-zhuan-yin-zi-de-wei-guan-jie-gou, apm-yin-zi-mo-xing]
sources: ["[202005290939]结合行业轮动的沪深300指数增强测试.md"]
---
# 开源金工因子库

## 概述

开源金工因子库是[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源证券金融工程团队]]自主构建的量化因子数据库，涵盖技术面、基本面等多个因子大类。因子库中的因子均经过严格的回测验证，是团队各类量化策略（如[[zhi-shu-zeng-qiang-ce-lue|指数增强策略]]）的核心信号来源。

## 因子分类与筛选

在[[hu-shen-300-zhi-shu|沪深300]]指数增强研究中，以多空IR≥1.5为筛选条件，从因子库中筛选出以下有效因子：

### 技术面有效因子
- **Technical_Last15MinVolumeRatio_20Day**：尾盘15分钟成交量比率因子
- **Technical_MixLIQ**：混合流动性因子
- **Technical_SmartMoney**：[[cong-ming-qian-yin-zi|聪明钱因子]]
- **Technical_IdealReversed**：基于[[fan-zhuan-yin-zi-de-wei-guan-jie-gou|反转因子微观结构]]的改进反转因子

### 基本面有效因子
- **Fundamental_TTM_ROE_PbSizeNeutral**：市净率规模中性化后的TTM ROE因子
- **Fundamental_TTM_ROA_PbSizeNeutral**：市净率规模中性化后的TTM ROA因子

## 因子处理流程

1. 缺失值使用行业中位数替代
2. 各因子去极值、标准化
3. 各因子之间进行对称正交化处理
4. 每个大类内以滚动6个月[[icir-jia-quan-fu-he-yin-zi|ICIR加权复合]]
5. 大类因子等权相加得到最终复合因子F