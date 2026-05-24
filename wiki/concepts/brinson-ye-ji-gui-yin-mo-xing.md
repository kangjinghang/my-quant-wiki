---
type: concept
title: Brinson业绩归因模型（PBSA）
created: 2021-09-10
updated: 2021-09-10
tags: [业绩归因, Brinson模型, 持仓分析]
related: [fama-french-san-yin-zi-gui-yin, zong-he-xuan-ji-yin-zi, fen-sai-dao-jing-xuan-chi-cang, pei-zhi-xing-ji-jin-hang-ye-guan-dian]
sources: ["[202109101509]华安金工如何借鉴赛道型基金持仓基于业绩归因视角量化基本面系列报告之四.md"]
---
# Brinson业绩归因模型（PBSA）

## 定义

基于持仓数据的绩效归因方法（Portfolio Based Style Analysis），由Brinson（1986）提出。该模型将基金组合相对于基准的超额收益拆分为行业配置收益、个股选择收益和交互收益三个部分。

## 核心拆分

1. **行业配置收益**：基金经理通过超配高景气行业、低配不景气行业获取的超额收益，反映行业配置能力
2. **个股选择收益**：在固定基准行业权重下，通过筛选优质股票在行业内获取的超额收益，反映选股能力
3. **交互收益**：行业配置和个股选择的协同效应

## 华安金工的改进

在[[sai-dao-xing-ji-jin-chi-cang-xuan-gu|赛道型基金持仓选股策略]]中，[[hua-an-jin-gong|华安金工]]对经典Brinson模型做了两项关键改造：

1. **行业内收益率不做归一化**：将虚拟组合收益率改为在行业内的实际收益率（用原始持仓市值权重计算），以反映基金经理在行业内的综合配置能力——配置权重高的行业往往研究更深入
2. **以半年报和年报全部持仓为准**：年报观察窗口12.31-3.31，半年报6.30-8.31

行业拆解以[[zhong-xin-yi-ji-hang-ye-zhi-shu|中信一级行业]]为基准，[[zhu-dong-gu-ji-zhi-shu|主动股基]]为业绩基准。

## 多层次应用

- **选基因子构建**：Brinson选股收益及其夏普比是[[zong-he-xuan-ji-yin-zi|综合选基因子]]的核心指标
- **分赛道精选**：将行业内选股收益加总至大类板块（周期/消费/TMT/医药/大金融），在每板块选50只基金构建[[fen-sai-dao-jing-xuan-chi-cang|分赛道精选持仓组合]]
- **行业配置观点提取**：配置收益用于识别配置能力强的基金，提取其[[pei-zhi-xing-ji-jin-hang-ye-guan-dian|行业观点因子]]

## 与CL模型的关系

维基已收录的[[cl-gui-yin-mo-xing|CL模型]]同为基金归因方法，但CL模型基于净值序列拆分择时与择券能力，Brinson模型基于持仓数据拆分行业配置与个股选择能力，两者互补。
