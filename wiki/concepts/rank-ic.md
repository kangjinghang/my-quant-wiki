---
type: concept
title: RankIC（排序相关系数）
created: 2026-01-09
updated: 2026-01-09
tags: ["因子评估", "统计指标", "秩相关", "因子评价", "量化投资", "相关系数", "量化研究"]
related: ["level2-gao-pin-yin-zi", "cong-ming-qian-yin-zi", "zhu-dong-mai-mai-yin-zi", "a500-fu-he-yin-zi", "zhi-shu-zeng-qiang", "duo-yin-zi-ce-lue-zhi-shu", "ke-ji-50-ce-lue-zhi-shu", "cheng-zhang-yin-zi", "di-bo-yin-zi", "yin-zi-fen-zu-shou-yi"]
sources: ["[202501141252", "[202502051427", "[202601091800"]融合多因子策略的科技指数科技50策略指数投资价值分析.md"]
---
# RankIC（排序相关系数）

RankIC（Rank Information Coefficient）即排序相关系数，是衡量因子选股预测能力的核心统计指标。其定义为因子值排序与未来收益排序之间的Spearman秩相关系数。

## 计算方法

$$RankIC = Corr(Rank(F), Rank(R))$$

其中 $F$ 为因子值，$R$ 为未来一段时间的股票收益率，$Rank(\cdot)$ 为排名函数。使用排序相关而非简单相关的好处是对极端值和分布形态更加稳健。

## 衍生指标

| 指标 | 定义 | 含义 |
|------|------|------|
| RankIC均值 | 多期RankIC的算术平均 | 因子预测方向的平均强度 |
| RankIC标准差 | 多期RankIC的标准差 | 因子预测的稳定性 |
| RankIC_IR | RankIC均值 / RankIC标准差 | 因子预测的信息比率，综合衡量效果 |

## 解释标准

- **RankIC均值**：绝对值越大，因子预测能力越强。通常>3%被认为有一定选股效果
- **RankIC_IR**：绝对值越大，因子效果越稳健。通常|IR|>0.5被认为效果较强
- **符号**：正号表示因子值越高未来收益越高（正向因子），负号表示因子值越低未来收益越高（反向因子）

## 科技行业样本空间内的实证

在[[科技行业样本空间|ke-ji-xing-ye-yang-ben-kong-jian]]内，2010/12/31~2025/9/30季度频次测试结果：

| 因子 | RankIC均值 | RankIC_IR | 效果评价 |
|------|-----------|-----------|---------|
| [[低波因子|di-bo-yin-zi]] | -10.25% | -0.96 | 最强（反向） |
| 价值 | 5.05% | 0.45 | 较强 |
| [[成长因子|cheng-zhang-yin-zi]] | 4.95% | 0.53 | 较强 |
| [[一致预期|yi-zhi-yu-qi]] | 3.45% | 0.44 | 中等 |
| 动量 | 4.02% | 0.27 | 一般 |
| 研发创新 | -0.33% | -0.03 | 微弱 |

## 与因子分组收益的关系

[[RankIC]]和[[因子分组收益|yin-zi-fen-zu-shou-yi]]是从不同角度评估因子有效性的两种互补方法。[[RankIC]]衡量因子整体排序与收益排序的相关性，而[[因子分组收益|yin-zi-fen-zu-shou-yi]]通过将股票按因子值分组比较各组超额收益，能更直观展示因子的单调性和多空收益空间。