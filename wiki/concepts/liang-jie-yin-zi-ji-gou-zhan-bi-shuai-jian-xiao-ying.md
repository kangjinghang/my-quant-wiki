---
type: concept
title: 量价因子的机构占比衰减效应
created: 2022-04-24
updated: 2022-04-24
tags: [量价因子, 机构持股, 因子有效性, 截面分析]
related: [tou-zi-zhe-jie-gou, yin-zi-qie-ge-lun, li-xiang-fan-zhuan-yin-zi, li-xiang-zhen-fu-yin-zi, cong-ming-qian-yin-zi]
sources: ["[202204241151]投资者结构与因子收益开源金工.md"]
---

# 量价因子的机构占比衰减效应

量价因子的机构占比衰减效应是[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工团队]]发现的核心截面规律：随着个股机构持股占比增加，量价因子的选股效果**单调递减**。

## 定义

在给定样本空间内，按个股机构持股比例从低到高等分N组，各组内量价因子的IC均值随机构占比增加而单调下降。机构持股比例最低组的因子选股效果最优。

## 验证范围

该效应在以下四个样本空间中均得到验证：
- 全A股样本（5分组）
- [[hu-shen-300-zhi-shu|沪深300]]样本（3分组）
- [[zhong-zheng-500-zhi-shu|中证500]]样本
- [[zhong-zheng-1000-zhi-shu|中证1000]]样本（5分组）

## 测试因子覆盖

**传统量价因子**：
- 20日涨跌幅（Ret20）、60日涨跌幅（Ret60）
- 20日波动率
- 20日换手率

**开源原创因子**：
- [[li-xiang-fan-zhuan-yin-zi|理想反转因子]]
- [[li-xiang-zhen-fu-yin-zi|理想振幅因子]]
- [[cong-ming-qian-yin-zi|聪明钱因子]]

所有因子均呈现一致的衰减规律。

## 跨指数对比

[[zhong-zheng-1000-zhi-shu|中证1000]]（低机构占比）的量价因子效果显著优于[[hu-shen-300-zhi-shu|沪深300]]（高机构占比），这一对比构成了衰减效应最有力的证据。

## 理论解释

量价因子本质上反映的是交易情绪与非理性行为。个人投资者比例越高（机构占比越低），非理性交易越活跃，量价因子的获利空间越大。机构投资者的交易行为更加理性，削弱了量价因子的预测能力。

## 与因子切割论的关联

本效应是[[yin-zi-qie-ge-lun|因子切割论]]在投资者结构维度上的成功应用——按机构占比切分因子收益，揭示因子有效性的精细结构。与此前按[[zhu-bi-cheng-jiao-jin-e-fen-bu|成交金额]]切分[[fan-zhuan-yin-zi-de-wei-guan-jie-gou|反转因子]]、按市场情境切分[[zhu-dong-mai-mai-yin-zi|主动买卖因子]]的方法论一脉相承。