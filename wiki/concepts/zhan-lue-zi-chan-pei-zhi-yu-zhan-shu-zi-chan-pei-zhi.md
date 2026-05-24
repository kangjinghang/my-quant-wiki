---
type: concept
title: 战略资产配置与战术资产配置
created: 2023-03-22
updated: 2023-03-22
tags: [战略资产配置, 战术资产配置, SAA, TAA, 资产配置流程]
related: [da-lei-zi-chan-pei-zhi, jun-zhi-fang-cha-mo-xing, black-litterman-mo-xing, feng-xian-ping-jia-yu-feng-xian-yu-suan-mo-xing]
sources: ["[202303222159]国君配置大类资产配置体系简析大类资产配置量化模型研究系列之一.md"]
---
# 战略资产配置与战术资产配置

战略资产配置（Strategic Asset Allocation, SAA）和战术资产配置（Tactical Asset Allocation, TAA）是[[da-lei-zi-chan-pei-zhi|大类资产配置]]流程的核心环节，两者最核心的区别在于投资期限不同。

## 战略资产配置（SAA）

SAA是基于长期投资目标和投资约束，从长期（一般为5-10年）角度确定大类资产的配置比例，目的是获取资产的Beta收益。多项学术研究表明，战略资产配置是投资组合收益和风险的主要驱动力量，重要程度远甚于个券选择和市场择时。

### 主要步骤
1. **形成资本市场假设（CME）**：分析大类资产长期风险收益特征，生成预期收益率、标准差和相关系数等输入变量。CME期限需与投资期限匹配，一般为5-10年
2. **选择资产配置模型**：常用模型包括恒定混合、[[jun-zhi-fang-cha-mo-xing|均值-方差模型]]、[[black-litterman-mo-xing|BL模型]]、[[feng-xian-ping-jia-yu-feng-xian-yu-suan-mo-xing|风险平价/预算模型]]、[[yin-zi-pei-zhi|因子配置模型]]等

### 三类配置视角
- **资产分配法（Asset-only）**：仅根据投资者资产形成配置方案
- **相对负债法（Liability-relative）**：考虑未来偿还负债的配置方案
- **目标导向法（Goals-based）**：将资产拆分为多个子组合对应不同投资目标

## 战术资产配置（TAA）

TAA是在SAA基础上，根据经济短期变化，通过分析预测资本市场中短期（数月至1年）走势，主动把握短期投资机会，适当偏离SAA基准调整组合内资产比例，以期获取Alpha收益。

### 核心特征
- TAA是**可选项**：在无特别投资观点时，应坚持SAA不做偏离
- 在管理人没有预测能力时，TAA只会增加风险和交易成本
- 主要调整原因：抓住短期市场机会增强收益；应对市场风险变化控制回撤；根据投资者要求暂时调整组合风险收益特征

## SAA与TAA的关系

忽略所有短期因素的影响，投资组合的默认中性持仓即为SAA。TAA是对SAA目标权重的短期偏离，本质上是对SAA的增强而非替代。