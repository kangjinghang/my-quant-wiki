---
type: concept
title: EasyBall Plus策略
created: 2023-08-13
updated: 2023-08-13
tags: [可转债, 量化策略, 动量因子, 低估值, 中金固收]
related: [easyball-ce-lue, dong-liang-yin-zi-zhuan-zhai, zheng-gu-yu-ti-chu, xi-la-zi-mu-ce-lue, qiang-shi-gu-bu-die, gong-fang-yi-ti]
sources: ["[202308131428]中金固收可转债详解进阶策略希腊字母与EasyBallPlus.md"]
---
# EasyBall Plus策略

## 定义

EasyBall Plus是在[[easyball-ce-lue|EasyBall]]基础上叠加120日正股[[dong-liang-yin-zi-zhuan-zhai|动量因子]]及[[zheng-gu-yu-ti-chu|正股预剔除]]的进阶可转债择券策略，由[[zhong-jin-gu-shou|中金固收]]于2023年正式发布。

## 三步构建流程

1. **正股预剔除**：排除K线出现非自然几何特征（异常操纵痕迹）的正股，避免动量信号失真
2. **EasyBall粗筛**：价格排名 + 溢价率排名之和取前50%，剔除高估值品种
3. **动量因子筛选**：取120日正股涨幅前30%的品种，筛选强趋势标的

### Python实现

```python
def easyball_plus(obj, codes, date, tempCodes, dfAssetBook):
    # 1. 预剔除
    tempCodes = st.selByWird(obj, codes, date, tempCodes, dfAsset)
    # 2. EasyBall
    tempCodes = easyball(obj, codes, date, tempCodes, dfAsset)
    # 3. 动量因子
    tempCodes = momentum(obj, codes, date, tempCodes, dfAsset)
    return tempCodes
```

实现基于[[ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia|可转债策略回测框架]]的[[han-shu-shi-bian-cheng-jie-kou|函数式编程接口]]，三个步骤简单堆叠即可。

## 回测表现

- **回测区间**：2017年12月29日至2023年7月31日
- **年化回报**：约28%
- **最大回撤**：14.4%（低于转债等权指数的15.3%）
- **Beta**：约1.19x
- **年化Alpha**：约10.3%
- **分年度表现**：2018年后各年均保持正超额收益

## 核心发现：协同效应

[[dong-liang-yin-zi-zhuan-zhai|动量因子]]单独使用效果平平——年化回报略高于等权但回撤达22.5%。但与EasyBall结合后效果质变：

- **机理**：动量强调"合理进攻"，代表趋势性；低估值转债成为趋势进攻的容器，"进可攻退可守"的性质为进攻性因子提供屏障
- **本质**：[[gong-fang-yi-ti|攻防一体]]——低估值+强动量的化学反应

## 失效模式

策略在两种状态下失效：

1. **市场大幅调整后**：动量靠前品种趋势也偏弱，无法选出"低估值+强正股"，反而错过反弹
   - 典型时段：2018年5-8月（[[qiang-shi-gu-bu-die|强势股补跌]]）、2022年4-7月（反弹中错过）
2. **市场典型过热**：强中选强遭遇挑战
   - 典型时段：2019年4-8月、2021年9-11月

## 动量指标选择

综合换仓频率与效果稳定性，6个月动量或"12m-6m"效果较好。各动量指标本质上差异不大。

## 策略局限

- 作者明确不在失效分析基础上继续优化，承认样本内观察的过拟合风险
- 2023年策略仅微幅跑赢等权——当年跑赢等权本身就有难度
- 建议投资者关注失效时段，落实到择时而非继续优化选券