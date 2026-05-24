---
type: concept
title: 综合资金流因子
created: 2024-01-28
updated: 2024-01-28
tags: [行业轮动, 资金流, 因子, 开源金工]
related: [da-xiao-dan-zi-jin-liu-hang-ye-lun-dong-mo-xing, gai-jin-zhu-dong-chao-da-dan-qiang-du-yin-zi, gai-jin-hang-ye-yang-qun-xiao-ying-yin-zi, da-dan-ji-duan-tu-po-xiao-ying, bei-xiang-zi-jin-hang-ye-lun-dong]
sources: ["[202401281739]以大小单为核心构建年化收益20的行业轮动组合开源金工.md"]
---
# 综合资金流因子

[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]2024年构建的行业轮动核心因子，通过合成超大单、小单、大单及北向资金四个维度的行业资金流信息，周频RankICIR达**2.03**。

## 构建流程

### 第一步：IND_EX_S（月频超大单+羊群效应）
- [[gai-jin-zhu-dong-chao-da-dan-qiang-du-yin-zi|改进主动超大单强度]]与[[gai-jin-hang-ye-yang-qun-xiao-ying-yin-zi|改进行业羊群效应]]等权合成
- 月频调仓下RankIC 9.28%，RankICIR 1.62
- 核心逻辑：**超大单本期强度较高且不位于高位，散户羊群效应较低且无大幅增加**

### 第二步：IND_L_N（周频大单+外资券商）
- [[da-dan-ji-duan-tu-po-xiao-ying|大单极端突破效应]]与外资券商净流入极端突破等权合成
- 大单极端突破回看10天、外资券商回看20天
- 周频调仓效果最优

### 第三步：频率对齐与合成
- 将月频IND_EX_S升频至周频（空缺值前向填充）
- 与周频IND_L_N等权合成
- 最终周频RankICIR **2.03**

## 因子解读

综合因子融合了四类市场参与者的行业配置信息：
- **超大单**（机构/主力资金）的行业偏好强度
- **非主动小单**（散户资金）的羊群效应（负向）
- **大单**的时序极端突破事件
- **外资券商**（交易型北向资金）的极端突破事件

其中外资券商的纳入与团队此前[[bei-xiang-zi-jin-hang-ye-lun-dong|北向资金行业轮动]]研究发现一致——[[jiao-yi-xing-yu-pei-zhi-xing-zi-jin|交易型资金]]具有显著更强的行业轮动能力。

## 应用
该因子是[[da-xiao-dan-zi-jin-liu-hang-ye-lun-dong-mo-xing|大小单资金流行业轮动模型]]的核心主体因子，在最终策略中与动量剔除、拥挤度过滤配合使用。