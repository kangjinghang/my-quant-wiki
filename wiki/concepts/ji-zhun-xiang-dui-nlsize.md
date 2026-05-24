---
type: concept
title: 基准相对NLSize
created: 2024-06-04
updated: 2024-06-04
tags: [风险因子, 非线性市值, 指数增强]
related: [fei-xian-xing-shi-zhi-feng-kong, barra-feng-xian-mo-xing, zuo-you-ce-xiang-dui-nlsize, fen-zu-size]
sources: ["[202406040800]专题研究非线性市值风控全攻略.md"]
---
# 基准相对NLSize

## 定义

[[fei-xian-xing-shi-zhi-feng-kong|非线性市值风控]]框架中的第一种创新方法。以个股的对数市值的平方与基准指数在对数市值平方上的加权暴露之间的距离，来衡量个股相对于特定基准指数的市值偏离度。

## 构建公式

$$\text{Benchmark Relative NLSize}_i = \left(\ln(\text{Cap}_i)\right)^2 - \sum_j w_j \left(\ln(\text{Cap}_j)\right)^2$$

其中 $w_j$ 为基准指数成分股的权重。该因子以基准指数的市值暴露为中心，越远离基准（无论左侧小微盘还是右侧大盘）取值越大。

## 与Barra NLSize的区别

传统Barra NLSize以全市场市值加权为中心构建，隐含的中盘中心是中证全指。而基准相对NLSize以特定宽基指数（如[[zhong-zheng-500-zhi-shu|中证500指数]]）的市值暴露为中心，能够精准刻画个股相对该基准的偏离度。

## 效果

- **中证500**：效果显著。今年最大回撤从-8.64%降至-2.7%，超额收益从3.45%升至6.77%，年化跟踪误差从10.79%降至7.69%，长期年化超额从22.46%微降至20.4%。
- **中证1000**：效果有限。今年最大回撤仅从-11.21%降至-7.71%，因为成分股数量众多时，基准左右两侧的暴露可能呈现非对称偏离，单因子约束无法精确控制。