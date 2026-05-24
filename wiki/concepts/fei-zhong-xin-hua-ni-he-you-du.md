---
type: concept
title: 非中心化拟合优度（Total R-Square）
created: 2020-11-10
updated: 2020-11-10
tags: [统计指标, 拟合优度, Barra, 模型评估]
related: [barra-cne5-mo-xing, cne5-jie-shi-li-shuai-jian-xian-xiang, zhong-yin-liang-hua-tuan-dui]
sources: ["[202011101842]有关Barra中国权益CNE5模型的思考下公众号.md"]
---
# 非中心化拟合优度（Total R-Square）

## 定义

Barra模型使用的"非中心化"拟合优度（Total R-Square），区别于常规计量学中的"中心化"拟合优度（Relative R-Square）。

## 两种定义对比

| 类型 | 公式 | 使用者 |
|------|------|--------|
| 非中心化拟合优度 | 1 - 残差平方和 / y的平方和 | Barra模型 |
| 中心化拟合优度 | 1 - 残差平方和 / 离差平方和 | 常规计量学 |

从经验上看，中心化拟合优度通常比非中心化拟合优度数值偏大。

## 在Barra模型评估中的应用

在[[barra-cne5-mo-xing|Barra CNE5模型]]的评估框架中，调整后非中心化拟合优度（Adj Total R-Square）是四大核心评估指标之一，用于衡量全体因子对A股收益率的整体解释度。

- 口径为月度测算的调整后R-Square的12个月移动平均值
- [[msci|MSCI]]官方披露的测试区间为1997-2011年
- [[zhong-yin-liang-hua-tuan-dui|中银量化团队]]复制的CNE5在2005-2011年间该指标约为50%，与官方高度吻合

## 关键发现

该指标是发现[[cne5-jie-shi-li-shuai-jian-xian-xiang|CNE5解释力衰减现象]]的核心工具——通过观察2013年后调整后拟合优度的时间序列变化，揭示了模型解释力的中枢持续下移趋势。