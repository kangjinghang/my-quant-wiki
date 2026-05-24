---
type: concept
title: ESG双轨打分法（PS/DS）
created: 2023-02-16
updated: 2023-02-16
tags: [ESG, 打分方法, 表现分数, 披露分数]
related: [ben-tu-hua-esg-ping-ji, guang-da-jin-gong, qiang-du-zhi-biao-dui-shu-hui-gui-da-fen, bai-fen-bi-zhi-biao-beta-fen-bu-da-fen]
sources: ["[202302161501]光大金工构建金融行业ESG评级体系议题选择权重设置如何更具子行业可比性E.md"]
---
# ESG双轨打分法（PS/DS）

借鉴彭博方法论，由[[光大金工]]在金融业ESG评级体系中采用的双轨打分机制。对每个四级指标分别计算表现分数（Performance Score, PS）和披露分数（Disclosure Score, DS），用DS修饰PS以奖励积极披露信息的企业。

## 表现分数（PS）

根据五大指标类型采用不同打分方法，分数区间[0,10]：

1. **强度指标**：采用[[强度指标对数回归打分]]，建立lnA = a·lnB + b + ε回归模型
2. **百分比指标**：采用[[百分比指标Beta分布打分]]，使用Beta分布CDF
3. **披露指标**：定量披露赋4/5分，定性披露赋2分，未披露赋0分
4. **分层指标**：对极端情况赋予低分
5. **二元指标**：正面Y赋10分/N赋0分，负面相反

## 披露分数（DS）

将披露情况分为I-V五级：
- I级（5分）：完整定量披露
- II级（4分）：部分定量披露
- III级（3分）：定性披露
- IV级（2分）：部分定性披露
- V级（0分）：未披露

二元指标无披露分数。

## 分数聚合

1. 四级PS加权汇总为三级PS
2. 三级DS = 四级DS总和 / 四级完美披露分数总和
3. 通过DS设定上限（UL）和下限（DL）修饰PS
4. 修饰后分数自下而上加权汇总为最终评分
