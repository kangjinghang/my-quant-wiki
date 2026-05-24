---
type: concept
title: Brinson模型（行业配置应用）
created: 2022-11-25
updated: 2022-11-25
tags: [Brinson模型, 业绩归因, 行业配置]
related: [difar-yu-dif-rank-ic-zhi-biao, hang-ye-lun-dong-you-xuan-ji-jin-chi]
sources: ["[202211250954]国君配置基金持仓还原在行业轮动上的应用行业配置研究07.md"]
---
# Brinson模型（行业配置应用）

经典的基于持仓数据的业绩归因模型，将组合相对于基准的超额收益分解为三个部分：

- **资产配置收益（AR）**：行业权重偏离基准带来的收益
- **选股收益（SR）**：行业内个股选择带来的收益
- **交互收益（IR）**：权重偏离与选股能力的交互效应

## 在行业维度的应用

当把Brinson模型应用在行业维度时，使用行业指数代替大类资产，AR即表示基金的行业配置收益：

> AR = Σ EWᵢ · (Rᵢ - Bᵢ)

其中EWᵢ为行业i的超配率（基金权重 - 基准权重），Rᵢ为行业i收益率，Bᵢ为基准中行业i的收益率。

## 动态化改进：DifAR

[[guo-jun-pei-zhi-tuan-dui|国君配置团队]]的关键创新是将静态超配率EW替换为**行业超配率的环比增加值ΔEW**，从而引入动态加仓信息，衡量基金的行业"轮动"能力而非单纯的"配置"能力：

> DifAR = Σ ΔEWᵢ · Rᵢ

详见[[difar-yu-dif-rank-ic-zhi-biao|DifAR与DifRankIC指标]]。