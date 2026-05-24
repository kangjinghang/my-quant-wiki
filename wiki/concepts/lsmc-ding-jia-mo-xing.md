---
type: concept
title: LSMC定价模型（最小二乘蒙特卡洛模拟）
created: 2023-09-20
updated: 2023-09-20
tags: [可转债, 定价, 蒙特卡洛, 期权, LSMC]
related: [ke-zhuan-zhai-ding-jia-mo-xing, meng-te-qia-luo-mo-ni, lsmc-jia-cha-yin-zi, ou-shi-qi-quan-jin-si]
sources: ["[202309202050]可转债定价模型探索与多因子组合策略可转债量化系列之一.md"]
---
# LSMC定价模型（最小二乘蒙特卡洛模拟）

## 定义

最小二乘蒙特卡洛模拟（Least-Squares Monte Carlo Simulation, LSMC）由Longstaff和Schwartz（2001）提出，是一种用于美式期权定价的数值方法。在[[ke-zhuan-zhai|可转债]]定价中，通过生成多条正股股价路径并从终点倒向演绎，利用最小二乘多项式回归估算期望存续价值（ECV），从而决定最优行权策略。

## 核心算法流程

### 1. 路径生成
对每支转债，根据正股价的随机微分方程（风险中性条件下几何布朗运动）生成N条从当前时点至到期日的股价路径，步长为一个交易日。

### 2. 倒向演绎
从终点T日开始逐日倒推：

- **T日**：转债收益 = max(平价, 到期赎回价格)
- **T-1日（触发赎回）**：收益 = max(平价, 提前赎回价格)，后续收益清零
- **T-1日（未触发赎回且平价>转股价）**：比较ECV与平价，若ECV < 平价则执行转股
- **其他情况**：继续持有

### 3. 期望存续价值估算
在截面上使用最小二乘多项式回归：

$$Y_t = a + bX_t + cX_t^2 + dX_t^3$$

其中$Y_t$为t时刻存续价值的现值，$X_t$为t时刻的转债平价。

### 4. 定价
将每条路径的收益和利息现金流折现到起始点，取平均值即为LSMC理论价格。

## 与BS模型的对比

| 指标 | LSMC模型 | BS模型 |
|------|----------|--------|
| 平均估值偏离 | 0.5% | -4.96% |
| MAPE | 5.66% | 9.71% |
| 赎回条款 | 纳入 | 忽略 |
| 系统性偏差 | 无 | 高估（忽略赎回权压缩） |
| 灵活性 | 高（可扩展更多条款） | 低 |

## 基本假设

- **排除下修条款**：转股价下修需股东大会批准，不可预测
- **排除回售条款**：行使条件苛刻，历史发生次数少
- **纳入赎回条款**：赎回条件触发后公司主动赎回
- **转股权优先于赎回权**：持有人可在强制赎回前先转股
- **股价服从几何布朗运动**：与BS模型一致

## 应用案例

[[dong-bei-zheng-quan-jin-gong|东北金工]]在2023年报告中应用LSMC模型：
- 回测区间2018/01-2023/08，评级A以上公募转债
- 基于LSMC定价构建[[lsmc-jia-cha-yin-zi|LSMC价差因子]]
- 与[[zhuan-zhai-zheng-gu-dong-liang-yin-zi|转债正股动量因子]]合成后形成"低估值+正股动量"策略

## 理论渊源

- Longstaff, F. A., & Schwartz, E. S. (2001). "Valuing American options by simulation: a simple least-squares approach." *The Review of Financial Studies*, 14(1), 113-147.
- Wilde, C., & Kind, A. H. (2005). "Pricing convertible bonds with Monte Carlo simulation."

## 局限性

- 计算成本较高，需要对每只转债生成多条路径并逐日回归
- 排除下修条款可能导致对含有下修预期的转债定价偏低
- 多项式回归的阶数选择影响定价精度