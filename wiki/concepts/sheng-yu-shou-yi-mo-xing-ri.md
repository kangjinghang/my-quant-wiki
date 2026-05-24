---
type: concept
title: 剩余收益模型（RI）
created: 2024-06-02
updated: 2024-06-02
tags: [估值模型, 剩余收益, 基本面分析]
related: [ji-ben-mian-cuo-wu-ding-jia-yin-zi-misv, jia-zhi-jue-jin-yin-zi, gu-zhi-yin-zi-ep-bp]
sources: ["[202406021433]中银多因子选股八价值掘金因子.md"]
---
# 剩余收益模型（RI）

## 定义

剩余收益（Residual Income, RI）定义为公司的净利润与股东要求报酬额之差：

> RI_t = NI_t - r × B_{t-1}

其中 r 为股东要求回报率，NI_t 为t时期的净利润，B_{t-1} 为t-1时期企业的账面价值。

## 理论推导

基于DCF理论，公司公允市值等于当前账面价值与预期剩余价值现值之和：

> V_t = B_t + Σ (RI_{t+k}) / (1+r)^k

一阶段剩余价值模型假设剩余收益RI以永续增速g增长，则：

> V_t = B_t + (RI_{t+1}) / (r - g)

### 与戈登增长模型的关系

戈登增长模型（Gordon Growth Model）基于永续增长股息折现确定股票内在价值，但对于不分红或分红异常的成长型公司难以适用。剩余收益模型以净利润和账面价值为基础，有效规避了这一局限性，适用范围更广。

## 在因子构建中的应用

[[zhong-yin-jin-rong-gong-cheng-tuan-dui|中银金融工程团队]]将一阶段剩余价值模型用于构建[[ji-ben-mian-cuo-wu-ding-jia-yin-zi-misv|基本面错误定价因子]]（MISV），通过截面回归估计市场隐含的股东要求回报率和剩余价值增长率，进而预测股票合理估值PB。

### 两种构建路径

1. **MISV_FY1**：使用Wind分析师一致预期（FY1）代表未来一年归母净利润
2. **MISV_TTM**：参考Peter（2007）的处理方式，使用TTM归母净利润，纳入业绩快报与预报数据

## 学术意义

剩余收益模型将传统估值方法从简单的比率比较（如EP/BP）提升到基于DCF理论的系统化估值框架，为[[gu-zhi-yin-zi-ep-bp|估值因子]]的改进提供了坚实的理论基础。该方法允许从截面回归中估算市场隐含参数（要求回报率r和增长g），具有更强的经济解释力。