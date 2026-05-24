---
type: concept
title: 偏误统计量
created: 2024-01-29
updated: 2024-01-29
tags: [风险模型, 统计检验, 验证指标]
related: [ke-zhuan-zhai-feng-xian-mo-xing, barra-duo-yin-zi-feng-xian-mo-xing, xie-fang-chai-ju-zhen-tiao-zheng-fang-fa]
sources: ["[202401291910]可转债风险模型构建与应用可转债量化系列之二.md"]
---
# 偏误统计量（Bias Statistic）

衡量风险模型预测准确性的核心统计指标，贯穿[[ke-zhuan-zhai-feng-xian-mo-xing|可转债风险模型]]构建与验证的全过程。

## 定义

$$B_i = \frac{1}{T} \sum_{t=1}^{T} \left(\frac{r_{it}}{\sigma_{it}}\right)^2$$

其中 $r_{it}$ 为实际收益，$\sigma_{it}$ 为模型预测的标准差。

## 统计含义

- 如果收益服从正态分布且风险预测准确，标准化收益 $r_{it}/\sigma_{it}$ 服从标准正态分布
- 当T足够大时，$B_i$ 也服从正态分布
- **95%置信区间**：$[1 - 1.96/\sqrt{T},\ 1 + 1.96/\sqrt{T}]$
- 偏误统计量落入置信区间内，可认为风险预测较为准确

## 在风险模型中的应用

偏误统计量用于验证[[xie-fang-chai-ju-zhen-tiao-zheng-fang-fa|协方差矩阵调整方法]]每一步的效果：

1. **Newey-West调整后**：偏误统计量基本处于置信区间内，偏离可控
2. **Eigenfactor调整后**：特征组合偏误统计量显著改善
3. **波动率偏误调整后**：优化效果最明显，偏误统计量持续处于置信区间内且接近1
4. **贝叶斯收缩后**：特异性波动率极端组合的偏误统计量向1收敛

## 特征组合偏误规律

在未经Eigenfactor调整时：
- **低方差组合**：偏误统计量显著大于1（真实波动被低估）
- **高方差组合**：偏误统计量小于1（真实波动被高估）