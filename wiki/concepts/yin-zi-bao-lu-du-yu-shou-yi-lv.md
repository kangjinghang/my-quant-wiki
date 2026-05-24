---
type: concept
title: 因子暴露度与因子收益率
created: 2020-11-04
updated: 2020-11-04
tags: [因子模型, 截面回归, Barra]
related: [barra-cne5-mo-xing, chun-yin-zi-zu-he, barra-yu-fama-yin-zi-mo-xing-bi-jiao]
sources: ["[202011040800]有关Barra中国权益CNE5模型的思考上.md"]
---
# 因子暴露度与因子收益率

理解Barra模型运作机制的基石概念。在[[barra-cne5-mo-xing|Barra CNE5模型]]中，因子的暴露度（Exposure）和收益率（Return）具有严格的数学定义和区分。

## 因子暴露度（Factor Exposure）

因子暴露度是指个股在某个因子上的标准化得分，近似理解为该股票的特定指标值。计算方式采用类似Z-Score标准化的方法：

$$X = \frac{p - \mu}{\sigma}$$

其中 $p$ 为原始因子值（如市净率），$\mu$ 和 $\sigma$ 为全市场截面的均值和标准差。

Z-Score标准化有两个深层目的：
1. **构建中性组合**：剔除均值使得"预期多空暴露度"为0，保证因子收益率代表多空中性组合的超额收益。
2. **统一量级**：将波动率统一调整为1，使各因子预期收益率处于同一维度，便于横向比较。

## 因子收益率（Factor Return）

因子收益率通过**截面回归**得到，代表因子的"预期收益率"。回归方程中，被解释变量为全市场各股票当期收益率，解释变量为期初可获取的因子暴露度X，回归系数即为因子收益率f，残差为股票的"特异性收益率"。

## 与Fama模型的区别

详见[[barra-yu-fama-yin-zi-mo-xing-bi-jiao|Barra与Fama因子模型比较]]——Fama的因子收益率是真实多空组合的收益率，Barra的因子收益率是截面回归的预期收益率（回归系数）。