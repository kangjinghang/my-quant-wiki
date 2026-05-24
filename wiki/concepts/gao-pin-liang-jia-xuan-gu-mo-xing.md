---
type: concept
title: 高频量价选股模型
created: 2025-03-25
updated: 2025-03-25
tags: [高频数据, 深度学习, 选股模型, 量价因子]
related: [gao-pin-shu-ju-di-pin-yin-zi, gpt-yin-zi-gong-chang, deng-liang-k-xian, tick-shu-ju, itransformer-zai-liang-hua-xuan-gu-zhong-de-ying-yong]
sources: ["[202503252259]华泰金工多角度改进高频量价选股模型.md"]
---
# 高频量价选股模型

## 定义

基于分钟线、逐笔成交、逐笔委托等高频数据构建的深度学习选股框架。利用高频数据中丰富的市场微观结构信息，通过神经网络模型合成选股因子，预测股票未来收益。与[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频因子]]研究范式相关但技术路径不同——后者侧重手工因子挖掘，本框架更强调端到端深度学习。

## 演进历程

### 第一代：GRU基线模型（2023）

[[hua-tai-jin-gong|华泰金工]]在《基于全频段量价特征的选股模型》（2023-12-8）中构建基线模型：
- 人工构建27个高频因子
- 通过GRU网络合成因子
- 预测未来10日总收益

### 第二代：三维度改进模型（2025）

在《多角度改进高频量价选股模型》（2025-3-21）中从三个维度全面升级：

1. **因子端**：引入[[gpt-yin-zi-gong-chang|GPT因子工厂]]，利用[[o1-preview]]从分钟线、[[deng-liang-k-xian|等量K线]]、[[tick-shu-ju|tick数据]]三类数据各生成100个因子
2. **模型端**：从GRU升级至Transformer架构，引入iTransformer和Crossformer的[[bian-liang-jian-zhu-yi-li|变量间注意力]]机制
3. **标签端**：从预测总收益改为预测逐日[[shou-yi-xu-lie-yu-ce|收益序列]]

## 核心性能指标（2025年改进版）

| 指标 | 数值 |
|------|------|
| 周度RankIC | 11.64%（集成后） |
| 全A多头年化超额收益 | 25.94% |
| 中证1000增强年化超额（80%约束） | 20.25% |
| 中证1000增强信息比率（80%约束） | 3.60 |

## 与其他研究流派的关系

- **vs. [[cong-ming-qian-yin-zi|聪明钱因子]]**（[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]）：同属高频数据选股，但聪明钱因子侧重分钟级手工特征提取，本框架采用深度学习端到端合成
- **vs. [[apm-yin-zi-mo-xing|APM因子模型]]**（开源金工）：APM关注日内上下午价格行为差异，本框架关注更全面的特征提取和模型架构优化
- **vs. [[jia-liang-gong-zhen-zhi-biao|价量共振指标]]**（[[hua-chuang-jin-gong|华创金工]]）：价量共振属于传统技术指标，本框架属于深度学习方法论

## 风险与局限

- 高频模型对市场微观结构依赖强，市场环境变化可能导致失效
- 近两年[[zhong-zheng-1000-zhi-shu|中证1000]]增强alpha出现衰减迹象，暗示赛道竞争加剧
- Transformer复杂性带来过拟合风险和计算成本增加
