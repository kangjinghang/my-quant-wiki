---
type: concept
title: 股价跳跃-扩散模型
created: 2022-09-20
updated: 2022-09-20
tags: [理论模型, 跳跃扩散, 高频数据, 波动率]
related: [yi-shi-xian-bo-dong-lv, yi-shi-xian-tiao-yue-bo-dong-yin-zi-zu, shang-xing-xia-xing-bo-dong-lv-fen-jie, da-cheng-xiao-cheng-tiao-yue-fen-jie]
sources: ["[202209201106]广发金融工程基于股价跳跃模型的因子研究高频数据因子研究系列九.md"]
---
# 股价跳跃-扩散模型

对数股价变动由三类过程叠加而成的随机过程模型：漂移过程、扩散过程（布朗运动）和跳跃过程（泊松过程）。该模型是对传统连续时间扩散模型的重要推广，能够刻画股价中不连续的急剧变化。

## 理论框架

对数股票价格满足：

> d(ln S) = 漂移项·dt + 波动率·dW + 跳跃项

等式右边三项分别代表：
1. **漂移过程：** 股价的趋势性变化
2. **扩散过程（布朗运动）：** 股价的连续性随机波动
3. **跳跃过程（泊松过程）：** 股价的不连续急剧变化

## 学理脉络

| 学者 | 贡献 |
|------|------|
| Merton（1980） | 早期提出高频收益率估计波动率的理论先驱 |
| Andersen等（2001） | 提出已实现波动率（RV），证明其收敛于二次变差 |
| Barndorff & Shephard（2004） | 证明跳跃波动可分离，提出多幂次变差估计法 |
| Barndorff等（2010） | 首次将RV分解为上行/下行波动率 |
| Aït-Sahalia & Jacod（2012） | 提出大程/小程跳跃波动分解方法 |
| Bollerslev等（2020） | 构建上行减下行波动不对称因子及归一化因子 |
| Yu等（2020） | 综合大小+方向双维度构建9个跳跃波动因子 |

## 在A股的应用

[[guang-fa-jin-rong-gong-cheng|广发金融工程]]基于此模型框架，在A股上系统构建了13种跳跃波动类型因子及其归一化版本，通过[[yi-shi-xian-tiao-yue-bo-dong-yin-zi-zu|已实现跳跃波动因子族]]的实证测试，发现跳跃波动分量比总体[[yi-shi-xian-bo-dong-lv|已实现波动率]]蕴含显著更高的Alpha信息。