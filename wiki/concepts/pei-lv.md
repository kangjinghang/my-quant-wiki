---
type: concept
title: 赔率（投资）
created: 2025-11-04
updated: 2025-11-04
tags: [赔率, 投资性价比, 风格轮动]
related: [sheng-lv, kai-li-gong-shi, da-xiao-pan-lun-dong, gu-zhi-cha-li-shi-fen-wei-shu]
sources: ["[202511040841]如何借助量化模型穿越大小盘行情.md"]
---
# 赔率（投资）

## 概述

赔率（Odds）借用自博彩术语，在投资中衡量某一交易策略或风格的"投资性价比"。具体定义为一段收益率序列中平均正收益与平均负收益绝对值之比。当赔率大于1时，表示押对时获得的收益大于押错时的亏损。

## 数学定义

$$Odds = \frac{\overline{return^+}}{|\overline{return^-}|}$$

其中 $\overline{return^+}$ 为正收益均值，$|\overline{return^-}|$ 为负收益绝对值均值。

## 赔率与估值的关系

[[zhao-shang-ding-liang-ren-tong-tuan-dui|招商定量任瞳团队]]的核心发现：市场风格的相对估值水平与其投资赔率呈负相关。

- **高估值风格**：已是"强弩之末"，继续上行空间小，切换时面临快速回落，赔率偏低
- **低估值风格**：处于"价值洼地"，反弹空间大，安全边际高，赔率较高

在[[da-xiao-pan-lun-dong|大小盘轮动]]中，[[gu-zhi-cha-li-shi-fen-wei-shu|估值差历史分位数]]与大小盘收益率差的投资赔率存在强线性关系（R²=0.94）。

## 与胜率的结合

赔率需与[[sheng-lv|胜率]]结合才有实际意义。高赔率但低胜率的策略可能不如中赔率高胜率策略。[[kai-li-gong-shi|凯利公式]]提供了将两者结合计算最优配置权重的数学工具。