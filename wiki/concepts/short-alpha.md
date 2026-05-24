---
type: concept
title: Short Alpha
created: 2021-11-11
updated: 2021-11-11
tags: [高频交易, 价格预测, 短期Alpha, 日内交易]
related: [suan-fa-jiao-yi, ri-nei-jiao-yi-t0, gao-pin-jin-gong, cong-ming-qian-yin-zi, gao-pin-shu-ju-di-pin-yin-zi]
sources: ["[202111111321]张红庆高频交易成交数据的挖掘与基于机器学习的策略优化.md"]
---
# Short Alpha

## 定义

Short Alpha是指对未来短期（秒级至分钟级）价格方向的预测能力。在[[suan-fa-jiao-yi|算法交易]]中，它是A-VWAP区别于D-VWAP的核心增量；在[[ri-nei-jiao-yi-t0|日内交易]]中，它是驱动交易决策的核心信号。

## 技术特征

- **频率**：每3秒（1个快照周期）给出一个方向判断
- **预测窗口**：观察t+n时刻的超额收益，n=30时可获**14bps超额收益**
- **应用场景**：
  - A-VWAP算法中的权重动态调整依据
  - 日内交易的入场/出场信号（需20bps以上预测机会才会出手，因印花税+手续费约13bps）

## 与高频因子研究的关系

[[zhang-hong-qing|张红庆]]在演讲中多次正面引用[[wei-jian-rong|魏建榕]]团队的[[cong-ming-qian-yin-zi|聪明钱因子]]等[[gao-pin-shu-ju-di-pin-yin-zi|高频数据低频因子]]研究成果，称赞其"IC和IR显著高于低频因子"，但同时指出"还没有进入真正的高频，还是基于分钟化数据"，建议"再往前走一步"进入Tick级/快照级数据。Short Alpha实质上代表了从"高频数据→低频因子"到"高频数据→高频策略"的进阶路径。

## 与既有概念的联系

Short Alpha的短期价格方向判断与[[zhu-dong-mai-mai-yin-zi|主动买卖因子]]的订单流方向分析属于同一研究范畴，均试图从市场微观结构中提取短期预测信号。区别在于Short Alpha直接面向交易执行层面的实时决策，而主动买卖因子面向日频选股。