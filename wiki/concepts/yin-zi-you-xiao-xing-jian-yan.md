---
type: concept
title: 因子有效性检验（IC/IR/分组回溯）
created: 2022-02-07
updated: 2022-02-07
tags: [因子检验, 量化方法论, IC, IR]
related: [esg-zong-he-ping-jia-yin-zi, cong-ming-qian-yin-zi, apm-yin-zi-mo-xing, gu-zhi-yin-zi-ep-bp]
sources: ["[202202071943]中银量化主题选股系列基于ESG视角的量化选股增强策略.md"]
---
# 因子有效性检验（IC/IR/分组回溯)

量化因子研究中验证因子对股票收益预测能力的标准化方法论，包含三个递进层次的检验。

## 检验层次

### 一、IC/IR检验

- **IC（信息系数）**：因子得分与下期收益率的相关系数，衡量因子的方向性预测能力。IC均值>0.03通常被视为有效阈值
- **IC_IR（信息比率）**：IC均值除以IC标准差（mean(IC)/std(IC)），衡量因子预测能力的稳定性。IC_IR>0.2通常被视为有效阈值
- **RLM方向**：统计作用方向是否稳定且符合经济逻辑

### 二、分组回溯检验

将所有截面期样本按因子得分分为N组（通常10组），检验各组收益率是否呈现理论预期的单调性。以[[esg-zong-he-ping-jia-yin-zi|ESG综合评价因子]]为例，分组1（得分最高）至分组10（得分最低）的收益率应单调递减。

### 三、超额收益检验

检验至少有1个分组相对基准指数有超额收益率。

## 在维基各因子研究中的应用

该方法论在维基收录的多篇因子研究中均有使用：

- [[cong-ming-qian-yin-zi|聪明钱因子]]：信息比率达3.74
- [[apm-yin-zi-mo-xing|APM因子模型]]：日内分时收益预测性梯度验证
- [[gu-zhi-yin-zi-ep-bp|估值因子]]/[[gu-zhi-bian-dong-yin-zi-dep|估值变动因子]]：ICIR 2.70
- [[esg-zong-he-ping-jia-yin-zi|ESG综合评价因子]]：IC均值>0.03，IC_IR>0.2