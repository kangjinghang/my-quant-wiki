---
type: concept
title: ETF申赎资金流因子
created: 2025-04-24
updated: 2025-04-24
tags: [资金流因子, ETF, 反转效应, 申赎数据]
related: [etf-lun-dong-ce-lue, zi-jin-liu-fan-zhuan-xiao-ying, san-wei-du-yin-zi-gou-jian-kuang-jia, zi-jin-liu-zhan-bi-yin-zi, kuan-ji-etf-gan-rao-ti-chu, fan-zhuan-yin-zi-de-wei-guan-jie-gou, bei-xiang-zi-jin-hang-ye-lun-dong]
sources: ["[202504241203]广发金工基于ETF申赎的ETF轮动策略.md"]
---
# ETF申赎资金流因子

基于ETF一级市场申购赎回数据构建的量化因子，用于预测ETF未来收益并进行[[ETF轮动策略|轮动配置]]。由[[广发金工]]团队在2025年首次系统研究。

## 核心特征

ETF申赎资金流因子总体呈现**反转特征**（[[资金流反转效应]]），即IC为负——相对较高资金流入的ETF后续预期有相对较差的市场表现。这与[[fan-zhuan-yin-zi-de-wei-guan-jie-gou|反转因子的微观结构]]中"大单成交是反转之力微观来源"的发现逻辑一致。

## 因子构建框架

因子构建采用[[三维度因子构建框架]]，从三个层级展开：

| 维度 | 说明 | 代表因子 |
|------|------|----------|
| ETF产品维度 | 单独计算每只ETF的资金流特征 | etf_flow, etf_flow_nlz_rolling_ma5 |
| 指数维度 | 汇总跟踪同一指数的多只ETF | index_flow2ast_ma5, index_flow2amt_ma5 |
| 个股维度 | 通过[[PCF申赎清单|PCF]]将资金流下沉至个股再汇总 | stock_flow2ast_ma5, stock_flow2amt_ma5 |

因子类型包括：
- **原始资金流（flow）**：直接申赎金额
- **[[资金流占比因子]]（flow2ast/flow2amt）**：资金流相对ETF规模或成交额的比值
- **百分位变换（nlz/nlz_rolling）**：时序百分比标准化
- **移动平均平滑（ma5/ma21）**：周度或月度平滑处理

## 绩效表现

回测区间2020.01.01–2025.04.18，五档分组多头5只ETF等权：

| 因子 | IC | 组合年化收益 | 备注 |
|------|-----|-------------|------|
| stock_flow2ast_ma5 | 6.0% | — | 个股维度，剔除宽基前 |
| stock_flow2amt_ma5 | 5.5% | 10.2%（未剔除）/ 15.3%（剔除宽基） | 最优因子 |

## 关键优化

[[宽基ETF干扰剔除]]是最重要的优化步骤。剔除中央汇金救市导致的宽基ETF异常流入后，最优组合年化收益从10.2%提升至15.3%，相对偏股混合基金指数超额年化12.3%。

## 与其他资金流因子的比较

- **与[[zhu-dong-mai-mai-yin-zi|主动买卖因子]]**：同为订单流/资金流类因子，但主动买卖因子基于tick级数据，ETF申赎因子基于一级市场日频数据
- **与[[bei-xiang-zi-jin-hang-ye-lun-dong|北向资金行业轮动]]**：同为"资金流→轮动"范式，但北向资金信号方向可能为正向（流入越多后续越好），ETF申赎呈反向（流入越多后续越差），差异源于资金属性不同

## 局限性

1. 分组收益中除多头外其他组区分度不明显，因子单调性有限
2. 多头组合仅5只ETF等权，策略容量受限
3. 未报告换手率、最大回撤等关键风险指标
4. ETF申赎资金流反转信号与价格反转因子的信息重叠程度尚不明确