---
type: concept
title: 市价订单因子
created: 2025-01-13
updated: 2025-01-13
tags: [因子, 订单流, 市价单, Level-2数据, 微观结构]
related: [shi-jia-ding-dan-yu-xian-jia-ding-dan, level-2-zhu-bi-ding-dan-shu-ju, gao-pin-shu-ju-di-pin-yin-zi, zhu-dong-mai-mai-yin-zi, guang-fa-jin-gong]
sources: ["[202501131049]广发金工牛市中的市价订单与相关因子.md"]
---
# 市价订单因子

基于[[level-2-zhu-bi-ding-dan-shu-ju|Level 2逐笔订单数据]]中[[shi-jia-ding-dan-yu-xian-jia-ding-dan|市价/限价]]分类构建的选股因子族，由[[guang-fa-jin-gong|广发金工]]安宁宁团队在"海量Level 2数据因子挖掘"系列（五）中提出。属于[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频因子]]研究范式的又一实例。

## 因子定义（8个）

| 因子名称 | 定义 | 选股效果 |
|---|---|---|
| MarketOrder_ratio | 市价单/全部订单 | 有效，超额年化5.91%~6.19% |
| MarketOrder_LimitOrder_ratio | 市价单/限价单 | 有效，超额年化5.89%~6.20% |
| MarketBuyOrder_MarketOrder_ratio | 市价买单/全部市价单 | 有效（非线性），超额年化1.71%~3.92% |
| MarketBuyOrder_LimitBuyOrder_ratio | 市价买单/限价买单 | 有效，超额年化5.69%~6.65% |
| MarketBuyOrder_LimitSellOrder_ratio | 市价买单/限价卖单 | 有效，超额年化5.70%~6.67% |
| MarketSellOrder_LimitBuyOrder_ratio | 市价卖单/限价买单 | 有效，超额年化6.53%~7.50% |
| **MarketSellOrder_LimitSellOrder_ratio** | **市价卖单/限价卖单** | **最优，超额年化6.65%~7.57%** |
| LimitBuyOrder_LimitOrder_ratio | 限价买单/全部限价单 | **无效** |

## 最优因子详解

MarketSellOrder_LimitSellOrder_ratio因子的核心逻辑为**反向因子**：市价卖出意愿越弱（比率越低），未来收益越好。

- **RankIC均值**：-6.6%
- **胜率**：25%（即75%时间因子方向正确但强度不同）
- **Top-30组合**：年化收益率13.66%，超额年化7.57%，夏普比率0.56，最大回撤36.72%
- **分档单调性**：显著

## 因子独立性

因子独立性检验是本研究的核心价值之一。通过与4类既有因子族计算相关系数，证明市价订单因子提供真正的增量信息维度：

| 对比因子族 | 相关系数范围 | 结论 |
|---|---|---|
| 大小单因子（94个） | -13%~10% | 高度独立 |
| 长短单因子（22个） | -19%~20% | 较为独立 |
| 集合竞价因子 | 1%~27% | 较为独立 |
| [[barra-feng-ge-yin-zi|Barra风格因子]] | -7%~23% | 较为独立 |

与Barra风格因子中相关性最高的三个分别为流动性因子、波动率因子和市值因子。

## 回测参数

- **选股范围**：[[shen-zheng-a-gu|深证A股]]
- **回测区间**：2019年3月至2024年9月
- **因子平滑**：5日滚动均值
- **换仓频率**：每20个交易日
- **交易费率**：双边千分之三
- **组合构建**：因子排序后取Top-K，多路径回测均值

## 与主动买卖因子的对比

[[zhu-dong-mai-mai-yin-zi|主动买卖因子]]（[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]）同样属于订单流因子谱系，但两者存在本质差异：

| 维度 | 市价订单因子 | 主动买卖因子 |
|---|---|---|
| 数据源 | 委托数据（订单分类） | 成交数据（主动买卖金额） |
| 核心分类 | 市价/限价 | 主动买入/主动卖出 |
| 选股范围 | 仅深证A股 | 全A股 |
| 理论逻辑 | 执行意愿（不设价格限制） | 交易 aggressiveness |

两者可能存在互补性——市价/限价分类捕捉的是执行方式维度，主动/被动分类捕捉的是成交方向维度，组合使用或可进一步提升信息比率。

## 局限性

1. **数据覆盖不对称**：上交所Level 2不标注订单类型，因子无法覆盖全A股
2. **牛市偏向**：2024年9月极端行情可能放大因子表现，非牛市环境稳健性待验证
3. **非线性特征**：MarketBuyOrder_MarketOrder_ratio呈现"两头高中间低"，买卖失衡因子的线性假设不完全成立
4. **因子方向稳定性**：RankIC胜率25%意味着最优因子仅在75%的时间方向正确
