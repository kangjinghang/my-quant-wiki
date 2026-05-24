---
type: concept
title: EVL因子
created: 2020-05-12
updated: 2020-05-12
tags: [量化因子, 市场微观结构, 交易者行为, 开源金工]
related: [cheng-jiao-zhan-bi-yin-zi, xiao-dan-cheng-jiao-e-yin-zi, xin-xi-ti-chun, cong-ming-qian-yin-zi, fan-zhuan-yin-zi-de-wei-guan-jie-gou]
sources: ["[202005120941]交易者行为与市值风格.md"]
---
# EVL因子

## 定义

EVL因子（Extra-Large Volume Residual Factor）是[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]提出的一种选股因子，通过将超大单占比因子对大单占比因子进行横截面线性回归，取残差作为新因子。该残差代表剔除了大单占比影响后"纯粹的"超大单行为信息。

## 构造方法

1. 在t时刻，记截面上超大单占比因子值为 $y_t$，大单占比因子值为 $x_t$
2. 作线性回归 $y_t = ax_t + b + \varepsilon_t$
3. 将残差 $\varepsilon_t$ 作为EVL因子值

类似方法可构造EVM因子（剔除中单占比）和EVS因子（剔除小单占比），三者均有不俗表现，其中EVL表现最优。

## 实证表现

| 指标 | 原始EVL | 市值中性化后 |
|------|---------|-------------|
| 年化多空收益 | 18.66% | 11.44% |
| ICIR | 1.85 | **2.39** |
| 最大回撤 | — | 6.09% |

市值中性化后ICIR从1.85提升至2.39，表现出在排除风格干扰后的极其稳健的纯粹alpha。

## 核心意义

- **解决了简单成交占比因子的局限**：简单的超大单占比因子虽表现好（年化16.31%），但市值中性化后收益骤降至4.60%，说明其本质是市值因子的代理变量。EVL通过[[xin-xi-ti-chun|信息提纯]]解决了这一问题
- **代表机构交易行为的纯粹信号**：超大单通常对应机构投资者，EVL因子提取了机构行为中超越市值效应和一般大单行为的独特信息
- **与[[cong-ming-qian-yin-zi|聪明钱因子]]形成互补**：两者都从机构（聪明钱）视角出发，但EVL因子从订单大小结构角度提取信号

## 背景

该因子是[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]在市场微观结构研究领域的系列成果之一，基于团队对A股[[zhu-bi-cheng-jiao-jin-e-fen-bu|逐笔成交金额分布]]的前期研究基础。