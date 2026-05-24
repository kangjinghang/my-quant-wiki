---
type: concept
title: 剩余收益估值因子（N因子）
created: 2023-11-21
updated: 2023-11-21
tags: [基本面因子, 估值因子, 剩余收益模型, 动态估值, 东北金工]
related: [jason-fu-he-ce-lue, gu-zhi-yin-zi-ep-bp, dong-tai-jia-zhi-tou-zi, gu-zhi-bian-dong-yin-zi-dep, sheng-yu-shou-yi-gu-zhi-mo-xing]
sources: ["[202311211716]JASONsalpha基本面量价复合策略.md"]
---
# 剩余收益估值因子（N因子）

[[jason-fu-he-ce-lue|JASON复合策略]]五个子因子之一，基本面正向因子。基于[[sheng-yu-shou-yi-gu-zhi-mo-xing|剩余收益估值模型]]计算公司内涵价值与市场价格的比率，是一种包含盈利预期信息的动态BP。

## 计算方法

基于剩余收益估值模型：

**V₀ = B₀ + Σ(REₙ/(1+rE)ⁿ) + CVN/(1+rE)ᴺ**

其中：
- B₀：当前账面价值
- REₙ：第n期剩余收益（当期利润中超过股东必要报酬率的溢价）
- CVN：持续价值（Terminal Value）
- rE：必要报酬率（折现率）

因子值 = V₀ / Price（内涵价值/市场价格）

数据来源：[[wan-de|万得（Wind）]] API及[[chao-yang-yong-xu|朝阳永续]] CON_FORECAST_STK 表（con_eps等字段）。

## 折现率处理

统一使用[[shang-zheng-zong-zhi|上证综指]]自1990年12月19日上市至折现日的年化回报作为折现率rE。当该水平低于永续增速（设定为6%）时，硬调为10%。团队此前对比研究表明不区分折现率仍有较好的选股效果。

## 因子特征

- **方向**：正向（内涵价值/价格越高越好）
- **IC均值**：全区间1.63%，2016年至今2.30%
- **需盈利因子正交**：与earnings yield相关性较高，进行了线性剔除
- **2014-2015年表现较差**：IC较常出现负向数值，超额最大回撤发生在该区间

## 与传统估值因子的关系

N因子可视为[[gu-zhi-yin-zi-ep-bp|估值因子（EP/BP）]]的动态升级版本：

- 静态BP仅反映当前账面价值/价格
- N因子通过[[sheng-yu-shou-yi-gu-zhi-mo-xing|剩余收益模型]]融入了未来盈利预期信息
- 与[[dong-tai-jia-zhi-tou-zi|动态价值投资]]理念一致——关注"价值创造能力"而非"当前便宜程度"
- 与[[gu-zhi-bian-dong-yin-zi-dep|估值变动因子（dEP）]]从不同角度实现动态估值思路