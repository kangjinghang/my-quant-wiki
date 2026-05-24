---
type: concept
title: Barra CNE5模型
created: 2020-08-24
updated: 2026-05-21
tags: [风险模型, 因子模型, 风格因子, 多因子模型, Barra, A股]
related: [liu-cun-shou-yi-shi-zhi-bi, tou-ru-zi-ben-shi-zhi-bi, shuang-yin-zi-lun-dong, yin-zi-bao-lu-du-yu-shou-yi-lv, chun-yin-zi-zu-he, barra-yu-fama-yin-zi-mo-xing-bi-jiao, yin-zi-zhong-xing-hua, msci-barra, gu-zhi-yin-zi-ep-bp, duo-chong-tian-bu-fa]
sources: ["[202008241515", "[202011040800"]华安金工留存收益投入资本视角下的估值因子改进量化基本面系列报告之一.md", "[202011040800]有关Barra中国权益CNE5模型的思考上.md"]
---
# Barra CNE5模型

## 概述

- **开发者**：明晟公司（MSCI，原Barra）
- **发布时间**：2012年6月
- **适用市场**：中国A股市场
- **模型类型**：多因子风险模型
- **升级版本**：2018年8月，MSCI公布了升级版本CNE6

Barra CNE5是目前国内机构投资者广泛使用的风险分析框架，将股票收益分解为国家因子、行业因子和风格因子。

## 模型结构

Barra CNE5定义的共同因子分为三大类：

1. **国家因子**：近似全市场规模加权的纯多头组合。
2. **行业因子**：多空组合——做多特定行业，做空国家因子（市场组合）。行业因子收益率为正意味着该行业跑赢市场。
3. **风格因子**：包含10个因子，各自的[[chun-yin-zi-zu-he|纯因子组合]]对该风格因子暴露度为100%，对其他所有因子暴露度为0。

## 十大风格因子

| 因子 | 英文名 | 简要说明 |
|------|--------|----------|
| Beta | Beta | 股票相对于市值加权指数的弹性系数，半衰期63个交易日 |
| Book-to-Price | BP | 账面市值比，即[[gu-zhi-yin-zi-ep-bp|估值因子]]中的BP |
| Earnings Yield | EP | 盈利收益率，即[[gu-zhi-yin-zi-ep-bp|估值因子]]中的EP |
| Growth | Growth | 盈利增长因子 |
| Leverage | Leverage | 杠杆因子 |
| Liquidity | Liquidity | 流动性因子 |
| Momentum | Momentum | 动量因子 |
| Non-linear Size | Non-linear Size | 非线性市值因子 |
| Residual Volatility | Residual Volatility | 残差波动率因子 |
| Size | Size | 市值因子 |

## 核心功能与应用

1. **风格暴露分析**：识别组合在不同风格维度上的偏离。
2. **风险归因**：将组合收益归因到各因子，将量化策略进行Barra归因已成为检测新Alpha的业界标准。
3. **组合优化**：控制特定风格暴露。
4. **预测组合波动率**：作为大类资产配置模型和交易拆单模型的基准输入参数。

## 技术实现要点

- **异常值处理**：推荐使用EUE3版本的保留排名映射法（而非USE4的截断缩尾法）。
- **空值处理**：推荐使用[[duo-chong-tian-bu-fa|多重填补法]]。
- **因子中性化**：通过OLS回归剔除与市值和Beta因子的共线性。
- **半衰期**：Beta因子计算中采用63个交易日的半衰期，赋予近期数据更高权重。

## 在本维基中的应用

### 估值因子的风险控制视角

CNE5中的BP因子和EP因子与现有维基中的[[gu-zhi-yin-zi-ep-bp|估值因子（EP/BP）]]直接对应。现有维基侧重于EP/BP作为Alpha因子的预测能力，而CNE5框架则将其纳入风险控制的因子正交化体系。

### REP与CCP多头组合的风格暴露差异

[[hua-an-jin-gong|华安金工]]使用Barra CNE5模型分析[[liu-cun-shou-yi-shi-zhi-bi|REP]]和[[tou-ru-zi-ben-shi-zhi-bi|CCP]]多头组合的风格暴露差异，发现：

| 风格维度 | REP多头组合 | CCP多头组合 |
|---------|-----------|-----------|
| Beta | 低 | 高 |
| 盈利 | 高 | 低 |
| 价值（BP） | 高 | — |
| 杠杆 | 低 | 高 |
| 市值 | — | 偏小 |

这些风格差异解释了两个因子在不同市场趋势下的相对表现，为[[shuang-yin-zi-lun-dong|双因子轮动]]策略提供了定量依据。