---
type: concept
title: 残差动量因子
created: 2023-08-07
updated: 2023-08-07
tags: [动量因子, 行业轮动, Fama-French, 残差收益]
related: [hang-ye-dong-liang-xiao-ying, long-tou-gu-dong-liang-yin-zi, xing-ye-lun-dong]
sources: ["[202308071129]国君配置金工价格动量因子在行业轮动上的效果研究行业配置研究系列09.md"]
---
# 残差动量因子

## 定义

残差动量因子是剔除Fama-French三因子（市场MKT、市值SMB、估值HML）影响后的特质收益动量。由Blitz等人（2011）首次提出，研究发现残差动量相比总收益动量具有更高的收益和夏普比率，且对市值和估值因子的风险敞口更低。

## 理论逻辑

传统动量因子对市值因子（SMB）和估值因子（HML）具有显著的风险敞口，这意味着传统动量策略的超额收益可能部分来源于对特定风格的暴露而非纯粹的动量效应。通过剥离Fama-French三因子的影响，残差动量因子提供了更"纯净"的动量信号。

## 计算方法

### 步骤一：时间序列回归

使用过去36个月的月度收益进行Fama-French三因子回归：

$$r_{i,T} = \alpha_i + \beta_{i,MKT} \cdot MKT_T + \beta_{i,SMB} \cdot SMB_T + \beta_{i,HML} \cdot HML_T + \epsilon_{i,T}$$

### 步骤二：提取残差

$$\epsilon_{i,T} = r_{i,T} - \hat{\alpha}_i - \hat{\beta}_{i,MKT} \cdot MKT_T - \hat{\beta}_{i,SMB} \cdot SMB_T - \hat{\beta}_{i,HML} \cdot HML_T$$

### 步骤三：标准化

使用过去12个月中前11个月的残差收益率进行标准化，得到残差动量因子。

### 行业层面两种计算方式

1. **先个股后合成**: 先计算成分股个股的残差动量因子，以等权或市值加权合成行业因子
2. **直接行业计算**: 将行业指数月度收益率直接对FF三因子回归（**实证效果更优**）

## 实证结果

基于[[guo-tai-jun-an-liang-hua-pei-zhi-tuan-dui|国泰君安量化配置团队]]在[[zhong-xin-yi-ji-hang-ye-zhi-shu|中信一级行业]]上的测试：

- **直接计算的行业残差动量因子效果优于个股合成方式**
- 多头相对基准年化超额收益6.14%
- 多空收益11.33%（在所有单因子中最高）
- 因子信号纯净，对市场风格的风险敞口低

## 在复合策略中的应用

残差动量因子（residual_industry）与[[long-tou-gu-dong-liang-yin-zi|龙头股动量因子]]（leading_mv_60_120）等权合成后，构成国君团队行业轮动策略的核心。两因子逻辑互补：龙头股动量捕捉行业内信息扩散的滞后性，残差动量则过滤掉市场共同波动的噪音。

## 相关学术文献

- Blitz, Huij, Martens (2011). Residual Momentum. Journal of Empirical Finance.
- 宋光辉等 (2017). 基于A股市场2006-2015年数据的残差动量效应实证分析。