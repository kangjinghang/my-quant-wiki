---
type: concept
title: 交易热度监控体系
created: 2026-01-20
updated: 2026-01-20
tags: [交易热度, 板块监控, 拥挤度, 逃顶]
related: [yong-ji-du-zhi-biao-zu, re-du-zhi-biao-pca, heng-xiang-ke-bi-li-shi-pian-duan-pi-pei, cheng-jiao-e-zhan-bi-zhi-biao, amihud-fei-liu-dong-xing-zhi-biao, yang-qun-xiao-ying-zhi-biao-csad, xing-ye-lun-dong]
sources: ["[202601201310]广发金工交易热度监控体系探讨.md"]
---
# 交易热度监控体系

由[[guang-fa-jin-gong|广发金工]]提出的系统性框架，用于监控概念、主题、板块行情走势的演绎，尤其是在情绪高涨时辅助逃顶。该体系包含纵向监控与横向对比两套方法论。

## 纵向监控体系

针对板块自身历史时序进行多维度监控：

| 维度 | 核心指标 | 含义 |
|------|----------|------|
| 估值 | 估值百分位（PE/PB历史分位数） | 百分位越高，板块可能已处于相对高位 |
| 流动性 | [[amihud-fei-liu-dong-xing-zhi-biao|Amihud非流动性指标]] | 单位成交额引起的价格波动，越大流动性越差 |
| 流动性 | [[pastor-stambaugh-liu-dong-xing-zhi-biao|Pastor-Stambaugh流动性指标]] | 基于超额收益反转特征，γ显著为负表明流动性差 |
| 流动性 | 换手率 | 成交额/总市值，反映交易活跃程度 |
| 拥挤度 | [[yong-ji-du-zhi-biao-zu|扩散指标、配对相关性、收益率峰度]] | 从趋势一致性、走势同质性、尾部极端性三角度衡量 |
| 系统性风险 | [[re-du-zhi-biao-pca|基于PCA的热度指标]] | 单一行业对市场系统性风险的贡献度 |
| 情绪 | [[yang-qun-xiao-ying-zhi-biao-csad|羊群效应指标（CSAD）]] | 捕捉市场参与者行为的一致性 |
| 量价关系 | 收盘价-成交额相关性 | 负相关预示趋势反转 |
| 交易集中度 | [[cheng-jiao-e-zhan-bi-zhi-biao|成交额占比指标]] | 单板块成交额/全市场成交额 |

## 横向对比另类体系

对于成分股数量有限的概念/主题板块，通过匹配"同等体量"（成分股数量、成交额占比、流通市值、近期涨幅）的历史可比板块走势，为当前行情未来演绎提供参考。详见[[heng-xiang-ke-bi-li-shi-pian-duan-pi-pei|横向可比历史片段匹配]]。

## 与其他框架的关系

- 与[[xing-ye-lun-dong|行业轮动]]互补：轮动关注配置切换，热度监控关注拥挤度与逃顶
- 与[[jia-liang-gong-zhen-zhi-biao|价量共振指标]]互补：华创从择时角度，广发从热度监控角度
- 与[[yin-zi-fen-yu|因子分域]]呼应：横向对比本质上是按板块特征分域的思路
- 与[[shi-chang-zhuang-tai-hua-fen|市场状态划分]]相关：拥挤度、羊群效应等可用于市场状态判断

## 局限性

- 覆盖11个以上指标，但各指标独立预测能力及彼此冗余性未讨论
- 可能存在高度共线性（如扩散指标与配对相关性）
- 未提供系统性回测（如信号触发后收益率统计、IC/IR等量化评估）
- 横向匹配方法在不同市场环境下的稳健性未讨论