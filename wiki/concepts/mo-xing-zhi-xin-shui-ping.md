---
type: concept
title: 模型置信水平
created: 2025-04-13
updated: 2025-04-13
tags: [模型评估, BL模型, 置信度]
related: [black-litterman-mo-xing, gradient-boosting-regressor, gu-shou-jia-zhi-neng-ti]
sources: ["[202504131421]中金固收智能体1BL模型小模型实践.md"]
---
# 模型置信水平

## 定义

模型置信水平是[[zhong-jin-gu-shou|中金固收]]在[[gu-shou-jia-zhi-neng-ti|固收+智能体]]框架中设计的关键接口，以量化小模型在测试集中预测偏离真实值一倍标准差以内的比例作为[[black-litterman-mo-xing|BL模型]]信心矩阵（Omega）的输入，替代传统的主观置信度设定。

## 设计逻辑

在传统BL模型中，投资者对自身观点的置信水平是主观设定的。中金固收的创新在于将这一主观设定替换为量化模型的客观表现指标：

```
置信水平 = 测试集中 |预测值 - 真实值| ≤ 一倍标准差 的比例
```

## 作用机制

- **高置信水平**：BL模型后验收益率更偏向小模型预测的观点，组合偏离基准更多
- **低置信水平**：BL模型后验收益率贴近先验收益率（基准配置），组合更保守

这一机制使得即使[[gradient-boosting-regressor|GBR小模型]]整体准确率有限，BL框架也能通过置信水平"过滤"不可靠的预测，自动降低低置信度观点对组合的影响。

## 实现代码

```python
# 模型输出偏离真实的幅度不大于一倍标准差
flag_win_rate = (y_test - y_pred).abs() / 252 * 21 <= (y / 252).std() * np.sqrt(252)
accuracy_rate = flag_win_rate[flag_win_rate].sum() / flag_win_rate.count()
```

## 开放问题

- 以"一倍标准差内正确率"衡量置信水平的理论依据和稳健性值得进一步探讨
- 不同资产类别的置信水平差异较大，如何动态调整阈值尚无定论