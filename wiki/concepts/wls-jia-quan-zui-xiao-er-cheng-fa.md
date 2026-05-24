---
type: concept
title: WLS加权最小二乘法
created: 2024-01-29
updated: 2024-01-29
tags: [回归方法, 风险模型, 统计方法]
related: [ke-zhuan-zhai-feng-xian-mo-xing, barra-duo-yin-zi-feng-xian-mo-xing]
sources: ["[202401291910]可转债风险模型构建与应用可转债量化系列之二.md"]
---
# WLS加权最小二乘法

[[ke-zhuan-zhai-feng-xian-mo-xing|可转债风险模型]]中用于计算因子收益的核心回归方法。

## 原理

在[[barra-duo-yin-zi-feng-xian-mo-xing|Barra多因子风险模型]]框架中，每个截面时刻将转债日收益序列对因子暴露进行回归，求解因子收益。

## 异方差处理

假设转债的特异性收益波动率与市值平方根成反比（市值越小波动越大），因此：

- **大市值转债**：赋予较大权重
- **小市值转债**：赋予较小权重
- **权重设定**：$w_n = \sqrt{\text{市值}_n}$ 的倒数

## 验证

通过OLS回归残差分析验证了异方差假设的合理性：按市值分组后，市值越小组的残差平方和越大，证实了加权必要性。

## 拟合效果

在[[ke-zhuan-zhai-feng-xian-mo-xing|可转债风险模型]]中，WLS回归R²均值**33.73%**，即约34%的转债收益变异可被26个行业因子和10个风格因子共同解释。