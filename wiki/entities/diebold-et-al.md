---
type: entity
title: Diebold et al.
created: 2023-12-07
updated: 2023-12-07
tags: [学者, 期限结构, 收益率曲线预测]
related: [nelson-siegel-mo-xing, diebold-2006-kuang-jia, shui-ping-yin-zi-fu-xie-lv-yin-zi-qu-lv-yin-zi]
sources: ["[202312071646]债券预期收益框架与久期择时策略开源金工.md"]
---
# Diebold et al.

## 基本信息

Diebold et al.是2006年经典论文《Forecasting the term structure of government bond yields》的作者团队，为即期收益率曲线预测提供了简洁而系统化的框架。

## 学术贡献

Diebold et al.（2006）提出了基于[[nelson-siegel-mo-xing|Nelson-Siegel模型]]的两步法即期曲线预测框架：

1. **截面拟合**：使用N-S模型将收益率曲线降维为水平、斜率、曲率三个因子
2. **时序预测**：对每个因子分别构建AR(1)自回归模型，利用均值回复特性形成预测

该框架被[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工团队]]在[[diebold-2006-kuang-jia|债券预期收益框架]]研究中作为起点进行复原与改进。开源金工发现，该框架中斜率与曲率因子在中国国债市场上预测有效，但水平因子因非平稳性成为预测瓶颈，由此发展出"预判+跟随"双视角的改进方案。