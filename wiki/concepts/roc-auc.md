---
type: concept
title: ROC/AUC
created: 2024-08-26
updated: 2024-08-26
tags: [模型评估, 分类指标]
related: [zhao-hui-lu, xin-yong-feng-xian-shi-bie-mo-xing]
sources: ["[202408261125]基于随机森林算法的信用风险识别模型.md"]
---
# ROC/AUC

## 定义

**ROC曲线**（Receiver Operating Characteristic Curve）通过绘制不同阈值下的真阳率（[[zhao-hui-lu|召回率]]）与假阳率（FPR）之间的关系来评估分类模型的排序能力，不受样本绝对数量和类别不平衡的影响。

**AUC**（Area Under the ROC Curve）是ROC曲线下面积，取值范围0.5（随机猜测）至1.0（完美区分），衡量模型对样本排序的整体能力。

## 在信用风险模型中的应用

在[[xin-yong-feng-xian-shi-bie-mo-xing|信用风险识别模型]]中，由于测试集中正样本（违约/信评下调）远少于负样本，传统的准确率、精确率等指标易出现偏差，因此采用ROC/AUC作为核心评估标准之一。

## 模型对比

- [[logistic-hui-gui|Logistic回归]]：AUC 0.84（排序能力强）
- [[sui-ji-sen-lin-suan-fa|随机森林]]：AUC 0.75（排序能力稍弱）

虽然Logistic回归AUC更高，但在信用风险预警场景中，[[zhao-hui-lu|召回率]]的优先级高于AUC，因此最终选择随机森林模型。