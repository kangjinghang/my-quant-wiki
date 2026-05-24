---
type: concept
title: 高频金工
created: 2021-11-11
updated: 2021-11-11
tags: [高频交易, 金融工程, 微观结构, Tick数据]
related: [short-alpha, suan-fa-jiao-yi, ri-nei-jiao-yi-t0, gao-pin-shu-ju-di-pin-yin-zi, cong-ming-qian-yin-zi, ju-lei-mo-xing-xuan-quan]
sources: ["[202111111321]张红庆高频交易成交数据的挖掘与基于机器学习的策略优化.md"]
---
# 高频金工

## 定义

高频金工是指利用Tick级/快照级行情数据构建短期预测模型的金融工程研究领域。区别于基于日频或分钟频数据的传统因子研究，高频金工直接面向秒级交易决策。

## 与高频数据低频因子的关系

[[zhang-hong-qing|张红庆]]在演讲中明确区分了两个层次：

1. **高频数据低频因子**（如[[cong-ming-qian-yin-zi|聪明钱因子]]、[[apm-yin-zi-mo-xing|APM因子模型]]）：利用日内高频数据构建日频/月频选股因子
2. **高频金工**：直接在Tick级/快照级数据上构建实时交易策略

他高度评价[[wei-jian-rong|魏建榕]]团队的高频数据低频因子研究（"IC和IR显著高于低频因子"），但指出"还没有进入真正的高频，还是基于分钟化数据"，建议"再往前走一步"。

## A股制度约束

由于A股主流股票市场是T+1制度而非T+0，高频金工在国内的应用场景相对有限，主要集中在：
- [[suan-fa-jiao-yi|算法交易]]（大单拆分执行）
- [[ri-nei-jiao-yi-t0|日内T+0交易]]（基于底仓或融券的日内回转）
- [[short-alpha|Short Alpha]]（秒级价格方向预测）

## 核心研究方向

- 成交量预测（MAPE衡量精度）
- 价格方向预测（[[short-alpha|Short Alpha]]）
- 时序pattern分析（[[ju-lei-mo-xing-xuan-quan|聚类模型选券]]）
- 多时间序列（MTS）板块联动模型
- 订单管理优化（本方价成交占比、tick-to-order延迟）