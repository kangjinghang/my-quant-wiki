---
type: concept
title: 左尾动量
created: 2023-06-02
updated: 2023-06-02
tags: [尾部风险, 动量, 市场异象]
related: [vov-xiao-ying, uoidr-yin-zi, yi-shi-xian-bo-dong-lv]
sources: ["[202306021946]基于高频数据的风险不确定性因子因子选股系列之五.md"]
---
# 左尾动量

左尾动量（Left-tail Momentum）指近期出现过极端下跌的股票，其尾部风险会持续而非消失，未来大概率延续较差表现的现象。该概念由Atilgan et al.（2020）在"Left-tail momentum: Underreaction to bad news, costly arbitrage and equity returns"中提出。

## 核心机制

1. 近期发生极端下跌的股票，尾部风险在短时间内不会消除
2. 投资者往往低估这种尾部风险的持续性
3. 极端下跌有较大概率在未来再次出现
4. 这种持续性被市场忽视，形成可利用的定价偏差

## 与风险因子的关系

左尾动量解释了尾部风险因子空头收益的来源：

- 尾部风险因子（如左尾cVaR）的bottom组显著表现较差
- 因子收益主要来自空头端
- 这一现象印证了投资者对尾部风险持续性的系统性低估

## 右尾的对应现象

类似逻辑适用于右尾：右尾风险较大的股票近期经历过极端上涨，但未来较差的表现可能来自于极端涨幅后的反转效应。实证显示右尾风险的反转效应可能比左尾动量更强。

## 在VOV效应因子中的应用

[[dong-bei-zheng-quan-jin-gong-tuan-dui|东北金工团队]]在构建尾部风险不确定性因子时，分别处理左尾和右尾风险：

- 左尾因子（ID_VOcVaR95）：Rank IC 5.04%，多头年化超额15.07%
- 右尾因子（ID_VOcVaR95_RT）：Rank IC 6.41%，多头年化超额18.20%
- 右尾因子表现优于左尾，暗示右尾反转效应在风险不确定性维度更强