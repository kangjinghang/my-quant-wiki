---
type: concept
title: 动态PB-ROE模型
created: 2024-09-02
updated: 2024-09-02
tags: [PB-ROE, 估值模型, 选股框架, 价值投资]
related: [pei-lu-yu-sheng-lu, dcf-di-yi-xing-yuan-li, yu-qi-gu-zhi, yi-zhi-yu-qi, gu-zhi-yin-zi-ep-bp, dong-tai-jia-zhi-tou-zi]
sources: ["[202409021153]股票投资中的赔率胜率DCF与PBROE.md"]
---
# 动态PB-ROE模型

由[[wang-qi|王琦]]基于[[jarrod-wilcox|Jarrod Wilcox]]1984年提出的经典PB-ROE框架扩展而来的选股模型，核心创新在于将静态PB-ROE关系动态化，引入[[yi-zhi-yu-qi|一致预期]]数据（ROE_FY1、PB_FY1）替代滞后指标。

## 理论基础

### 经典PB-ROE（Wilcox, 1984）

假设企业增长为二阶模型、PB终值为1、增速和分红率不变，推导得出当前PB与预期ROE正相关。

### 剩余收益估值模型推导

等式左侧为账面价值的内涵价值，由当前净资产和预期ROE与必要报酬率的差决定。静态理解下，同等预测PB水平，高预期ROE对应高当前静态PB。实证显示预期ROE与PB_LF的拟合效果优于静态ROE与PB_LF。

## 核心结论

从动态角度理解，**高预期ROE + 低PB**同时具备高胜率和高赔率属性：
- **胜率**在ROE和必要报酬率的估计中得到表达
- **赔率**在市场价格与折现价值对比的预期PB中呈现

## 实证验证

以[[zhong-xin-yi-ji-hang-ye-zhi-shu|中信一级行业]]为单位，PB_LF×ROE_FY1双变量分组（2019-2024）结果：

1. **盈亏比**：ROE_FY1较低时低PB_LF盈亏比更高；综合对比时低PB低ROE_FY1的盈亏比占优情况更多
2. **胜率**：PB_LF较低时高ROE_FY1股票池正收益股票数量更多；综合对比时低PB高ROE_FY1的胜率占优情况更多
3. **合并观察**：各行业的低PB组别更容易实现高盈亏比或高胜率，部分行业可能同时出现高胜率和高盈亏比

## 方法论警示

报告强调必须使用期初的"预期ROE"而非"未来实际ROE"进行回测，后者存在前视偏差。市场根据ROE预期和预期变化进行交易，越接近预期终点预期值与实际值偏差越小。

## 与相关概念的联系

- 深化[[dong-tai-jia-zhi-tou-zi|动态价值投资]]理念：不仅关注估值变动，更强调估值与基本面预期的动态匹配
- 对[[gu-zhi-yin-zi-ep-bp|估值因子（EP/BP）]]的改进方向：单纯低BP策略存在缺陷，需结合ROE预期动态看待
- 统一[[pei-lu-yu-sheng-lu|赔率与胜率]]的分析框架
