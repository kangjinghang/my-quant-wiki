---
type: concept
title: 召回率
created: 2024-08-26
updated: 2024-08-26
tags: [模型评估, 分类指标]
related: [roc-auc, xin-yong-feng-xian-shi-bie-mo-xing, sui-ji-sen-lin-suan-fa]
sources: ["[202408261125]基于随机森林算法的信用风险识别模型.md"]
---
# 召回率

## 定义

召回率（Recall），又称真阳率（TPR, True Positive Rate）或灵敏度（Sensitivity），衡量所有实际为正的样本中被正确预测为正的比例：

Recall = TP / (TP + FN)

其中TP为真正例，FN为假反例（漏检）。

## 在信用风险模型中的关键意义

对于[[xin-yong-feng-xian-shi-bie-mo-xing|信用风险识别模型]]，召回率是比AUC更重要的评估指标：
- 召回率高→违约主体被及时识别的概率高→有效预警
- 召回率低→漏检多→信用暴雷无法提前规避

这一选择体现了"宁可信其有不可信其无"的风险预警原则——宁可多误判一些正常债券为高风险，也不能遗漏真正会发生违约的债券。

## 模型对比

| 模型 | 召回率 | AUC |
|------|--------|-----|
| [[sui-ji-sen-lin-suan-fa|随机森林]] | **0.86** | 0.75 |
| [[logistic-hui-gui|Logistic回归]] | 0.55 | 0.84 |

随机森林召回率远优于Logistic回归，因此被选为信用风险识别的优选模型。