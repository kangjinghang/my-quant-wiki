---
type: concept
title: 昼夜收益分离
created: 2020-09-02
updated: 2020-09-02
tags: [方法论, 收益分解, 市场微观结构, 反转因子]
related: [huang-jin-fen-ge-fan-zhuan-yin-zi, ge-ye-tiao-kong-yin-zi, zhou-ye-he-cheng-yin-zi, fan-zhuan-yin-zi-de-wei-guan-jie-gou, ri-nei-fen-shi-shou-yi-yu-ce-xing-ti-du]
sources: ["[202009021519]华安金工昼夜分离隔夜跳空与日内反转选股因子市场微观结构剖析之九.md"]
---
# 昼夜收益分离

## 定义

将对数日度收益率（close-to-close）拆分为隔夜收益率（close-to-open）与日内收益率（open-to-close）两部分之和，分别考察各自的选股预测能力，并独立提取Alpha信息的因子构建方法论。

## 核心发现

- **日内强反转**：日内累计涨跌幅IC为-6.37%，rankIC为-7.62%，呈现强烈的反转效应
- **隔夜弱动量**：隔夜累计涨跌幅IC为+2.00%，rankIC为+3.00%，呈现轻微的动量倾向
- 两者方向相反，混在一起时互相抵消，导致原始反转因子多头Alpha被侵蚀

## 方法论意义

传统反转因子等于隔夜与日内两部分之和，但两部分对未来收益的预测方向不一致。昼夜分离的核心思想是：

1. **日内段**：提取纯净反转信号，进一步通过[[huang-jin-fen-ge-fan-zhuan-yin-zi|黄金分割反转因子]]优化
2. **隔夜段**：传统上被视为噪音，但通过[[ge-ye-tiao-kong-yin-zi|隔夜跳空因子]]可从绝对值角度提取增量信息
3. **合成**：两部分按6:4权重合成为[[zhou-ye-he-cheng-yin-zi|昼夜合成因子]]

## 与其他方法的关系

- 与[[fan-zhuan-yin-zi-de-wei-guan-jie-gou|W式切割]]互补：W式切割从交易规模维度（大单vs小单）改进反转因子，昼夜分离从时间维度（隔夜vs日内）改进反转因子
- 深化了[[ri-nei-fen-shi-shou-yi-yu-ce-xing-ti-du|日内分时收益预测性梯度]]：从隔夜（弱正向动量）→早盘（过渡期）→10点后至收盘（强负向反转）的完整梯度

## 适用范围

- 在中小市值股票（[[zhong-zheng-500-zhi-shu|中证500]]、中证1000、全A）中效果显著
- 在[[hu-shen-300-zhi-shu|沪深300]]大市值股票中改进不显著，因大盘股定价效率高、投机性弱