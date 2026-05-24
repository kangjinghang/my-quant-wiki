---
type: concept
title: tick数据
created: 2025-03-25
updated: 2025-03-25
tags: [高频数据, tick, 订单簿, 市场微观结构]
related: [gpt-yin-zi-gong-chang, gao-pin-liang-jia-xuan-gu-mo-xing, zhi-qing-jiao-yi-gai-lv-pin]
sources: ["[202503252259]华泰金工多角度改进高频量价选股模型.md"]
---
# tick数据

## 定义

每3秒更新的高频行情数据，包含10个档位的买卖盘量价信息。相比分钟线数据更新频率更高、信息更丰富，是市场微观结构研究的重要数据源。

## 数据内容

tick数据包含以下信息：
- 10个档位的买入价、买入量、买入笔数
- 10个档位的卖出价、卖出量、卖出笔数

## 在因子生成中的应用

在[[hua-tai-jin-gong|华泰金工]]的[[gpt-yin-zi-gong-chang|GPT因子工厂]]中，tick数据用于捕捉以下特征：
- **流动性**：通过买卖盘深度衡量市场流动性
- **订单不平衡**：买卖盘量价差异反映的订单流方向性

额外引入的针对性算子包括档位求和、档位求差等，再利用[[o1-preview]]生成100个因子。

## 相关概念

tick数据是[[zhi-qing-jiao-yi-gai-lv-pin|知情交易概率（PIN）]]等市场微观结构指标的数据基础，也是[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频因子]]研究范式的核心数据来源之一。
