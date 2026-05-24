---
type: entity
title: MSCI / Barra
created: 2020-11-04
updated: 2026-05-23
tags: [金融机构, 指数提供商, 风险模型, MSCI, 组织, 多因子]
related: ["barra-cne5-mo-xing", "barr-rosenberg", "zhong-yin-liang-hua-tuan-dui", "barra-duo-yin-zi-feng-xian-mo-xing", "ke-zhuan-zhai-feng-xian-mo-xing", "wang-qi", "dong-bei-jin-gong-yan-jiu"]
sources: ["[202011040800", "[202401291910"]有关Barra中国权益CNE5模型的思考上.md", "[202401291910]可转债风险模型构建与应用可转债量化系列之二.md"]
---
# MSCI Barra

全球著名的金融数据与指数提供商，现为MSCI（明晟）旗下产品线。Barra由学者[[barr-rosenberg|巴尔·罗森伯格（Barr Rosenberg）]]于1975年创立，专注于多因子风险模型的开发。后被MSCI收购，Barra模型进一步被推广至全球资本市场。其风险模型是全球机构投资者进行组合风险管理、绩效归因和资产配置的行业标准。

## 核心方法论

Barra模型的核心思想是将资产收益拆解为共同因子收益与特异性收益，实现协方差矩阵降维。因子收益协方差矩阵的四步调整流程为：

1. **Newey-West** 自相关调整
2. **Eigenfactor** 特征因子调整
3. **波动率偏误调整**（Volatility Bias Adjustment）
4. **贝叶斯收缩**（Bayesian Shrinkage）

该四步协方差调整流程被[[wang-qi|王琦]]团队完整复刻至[[ke-zhuan-zhai-feng-xian-mo-xing|可转债风险模型]]中。

## 主要产品线

Barra在近50年间陆续发布了针对不同国家和市场的多因子风险模型版本：

- **USE4**：美国股票市场风险模型（第四版），采用截断缩尾法处理异常值。包含上述四步协方差调整流程，是[[dong-bei-jin-gong-yan-jiu|东北金工]]构建转债风险模型的核心参考。
- **EUE3**：欧洲市场风险模型（第三版），采用保留排名的映射法处理异常值，被[[zhong-yin-liang-hua-tuan-dui|中银量化团队]]推荐为更优方案。
- **CNE5**：中国A股权益市场风险模型（第五版），2012年6月发布，包含国家因子、29个行业因子和10大类风格因子。目前被中国机构投资者广泛使用。
- **CNE6**：中国A股权益市场风险模型（第六版），2018年8月发布，在因子数量和因子构成上对CNE5进行了调整。

## 核心应用领域

1. **组合波动率预测**——发达国家机构投资者最常用的功能。
2. **收益归因与风格判定**——广泛应用于全球资产管理公司的风险管理和资产配置部门。

## 关键文献

- Menchero, J.G., Orr, D.J., & Wang, J. (2011). *The Barra US Equity Model (USE4) Methodology Notes*
- Menchero, J., Wang, J., & Orr, D.J. (2011). *Eigen-adjusted covariance matrices*
- Orr, D.J., Igor, M., & Adam, N. (2012). *The Barra China Equity Model (CNE5) Empirical Notes*