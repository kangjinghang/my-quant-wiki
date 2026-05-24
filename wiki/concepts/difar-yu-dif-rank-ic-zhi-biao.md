---
type: concept
title: DifAR与DifRankIC指标
created: 2022-11-25
updated: 2022-11-25
tags: [基金评价, 行业轮动能力, Brinson改进]
related: [brinson-mo-xing-hang-ye-pei-zhi-ying-yong, hang-ye-lun-dong-you-xuan-ji-jin-chi, guo-jun-pei-zhi-tuan-dui]
sources: ["[202211250954]国君配置基金持仓还原在行业轮动上的应用行业配置研究系列07.md"]
---
# DifAR与DifRankIC指标

由[[guo-jun-pei-zhi-tuan-dui|国君配置团队]]提出的基金行业轮动能力评价双指标，基于[[brinson-mo-xing-hang-ye-pei-zhi-ying-yong|Brinson模型]]的动态化改进。

## DifAR（动态行业配置收益）

将Brinson模型中静态超配率EW替换为环比增加值ΔEW：

> DifAR = Σ ΔEWᵢ · Rᵢ

- **ΔEWᵢ**：行业i的超配率环比增加值（本季超配率 - 上季超配率）
- **Rᵢ**：行业i当期收益率

DifAR衡量基金**动态加仓**方向是否正确——若基金增持的行业恰好是表现好的行业，则DifAR为正。取过去6个月累计值作为最终指标。

## DifRankIC（动态行业配置秩相关系数）

计算基金期初行业超配率环比增加值ΔEW与各行业当期收益率的**秩相关性**（Spearman Rank Correlation）：

> DifRankIC = RankCorr(ΔEW, R)

引入该指标的动机：仅用DifAR可能受少数行业主导（如某个行业大幅超配且大涨），DifRankIC则衡量基金行业配置比例排序与行业收益率排序的整体一致性。取过去6个月累计值。

## 双指标筛选逻辑

两个指标共同使用，互为补充：
- **DifAR**：衡量方向性能力（加仓方向对不对）
- **DifRankIC**：衡量排序性能力（行业排序准不准）

筛选条件：过去6个月DifAR和DifRankIC之和均处于市场前25%水平。

## 在优选基金池中的应用

两个指标是[[hang-ye-lun-dong-you-xuan-ji-jin-chi|行业轮动优选基金池]]的核心筛选条件，用于从宽基基金池中识别具有真正行业轮动能力的"聪明基金"。