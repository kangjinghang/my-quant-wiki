---
type: concept
title: MAD法（绝对中位差）
created: 2024-09-25
updated: 2024-09-25
tags: [统计方法, 异常值处理, 数据预处理]
related: [she-hui-ze-ren-wu-yin-zi-ti-xi, esg-di-ceng-zhi-biao]
sources: ["[202409250901]招商定量深度报告巡礼之二十六社会责任评价中的Alpha.md"]
---
# MAD法（绝对中位差）

## 定义

基于均值方差法改进后的异常值处理方法。MAD（Median Absolute Deviation）即绝对中位差，是数据点与中位数之间绝对偏差的中位数，相比标准差对异常值更具鲁棒性。

## 处理逻辑

1. 计算数据的中位数和绝对中位差MAD
2. 设定阈值（通常为若干倍MAD）
3. 超出阈值的异常值替换为临界值（Winsorize处理）

## 在社会责任因子构建中的应用

在[[she-hui-ze-ren-wu-yin-zi-ti-xi|社会责任五因子体系]]的数据预处理中，[[zhao-shang-ding-liang-ren-tong-tuan-dui|招商定量团队]]采用MAD法对[[esg-di-ceng-zhi-biao|ESG底层指标]]中由小概率事件引起的异常值进行处理。例如对"人均职工福利费"指标处理后，数据异常值问题明显改善，分布更加合理。