---
type: concept
title: Delta对冲收益复制策略
created: 2023-09-08
updated: 2023-09-08
tags: [Delta对冲, 收益复制, ETF策略, 衍生品对冲]
related: [zi-dong-shu-hui-xing-qi-quan-chan-pin, qiao-ru-qiao-chu-zhang-ai-tiao-kuan, delta-ji-duan-zhi-feng-xian, dan-lu-jing-ce-lue, duo-lu-jing-he-bing-jian-cang-ce-lue, meng-te-qia-luo-mo-ni]
sources: ["[202309080841]广发金融工程基于ETF的自动赎回型期权产品收益复制策略.md"]
---
# Delta对冲收益复制策略

## 概述

Delta对冲收益复制策略是[[guang-fa-jin-rong-gong-cheng|广发金融工程]]团队提出的一种量化交易策略，核心思想是利用Delta对冲原理，假设发行了一个以ETF为标的的[[zi-dong-shu-hui-xing-qi-quan-chan-pin|自动赎回型期权产品]]（实际未发行），对标的ETF进行对应Delta的买卖操作，构建理论上价值与产品相近的头寸。

## 原理

记产品价值为V、标的资产价格为S，Delta = ∂V/∂S。发行方发行产品后头寸为-V，进行Delta对冲后头寸变为-V + Delta × S。策略的核心操作是**买入Delta份标的资产**，使组合不受标的价格小幅变化影响。

- 标的资产价格下跌时，|Delta|上升，需买入更多标的资产
- 标的资产价格上涨时，|Delta|下降，需卖出部分标的资产

## Delta估算方法

采用[[meng-te-qia-luo-mo-ni|蒙特卡洛模拟]]（10万条路径）进行估算：

1. 在标的价格服从几何布朗运动假设下，生成N条随机价格序列
2. 分别计算原路径和资产价格变化后路径的产品到期价值期望（payoff0和payoff1）
3. Delta = (payoff1 - payoff0) / (S_start × pct_chg)

## 两种策略形态

### 单路径策略

以某交易日为合约起始日，日频按Delta调仓至到期或敲出结束。详见[[dan-lu-jing-ce-lue|单路径策略]]。

**回测结果**（2018-2023年）：
- 平均年化收益：23.51%
- 胜率：87.76%
- 盈亏比：1.26
- 亏损样本平均年化收益：-23.97%

### 多路径合并建仓策略

每日新增一个单路径策略，交易所有策略Delta之和，252个交易日后全部平仓。详见[[duo-lu-jing-he-bing-jian-cang-ce-lue|多路径合并建仓策略]]。

**回测结果**（2018-2023年）：
- 平均年化收益：6.11%
- 胜率：81.65%
- 盈亏比：1.94
- 亏损样本平均年化收益：-4.4%

## 资金账户体系

策略涉及完整的账户设置：
- **现金账户**：初始资金及交易资金流动
- **保证金账户**：融券保证金（保证金率60%）
- **多头/空头市值**：ETF持仓的市值追踪
- **融券名义本金**：做空ETF的融券金额
- **融券利息**：融券成本（年化8%）

总资产 = 多头市值 + 剩余融券名义本金 - 空头市值 - 待还融券利息 + 保证金账户 + 现金账户

## 策略局限性

- 产品参数（票息20%等）为假设值，实际市场报价可能差异较大
- 以收盘价调仓，未考虑滑点和冲击成本
- 融券券源可获得性未做约束
- [[delta-ji-duan-zhi-feng-xian|Delta极端值]]需要阈值控制