---
type: concept
title: 模型集成（多模型复合因子）
created: 2025-03-25
updated: 2025-03-25
tags: [模型集成, 复合因子, Transformer, 稳健性]
related: [itransformer-zai-liang-hua-xuan-gu-zhong-de-ying-yong, gao-pin-liang-jia-xuan-gu-mo-xing]
sources: ["[202503252259]华泰金工多角度改进高频量价选股模型.md"]
---
# 模型集成（多模型复合因子）

## 定义

将多个不同架构的深度学习模型的预测结果进行等权集成，以提升选股因子的稳健性和预测能力。

## 华泰金工的实践

在[[gao-pin-liang-jia-xuan-gu-mo-xing|高频量价选股模型]]中，[[hua-tai-jin-gong|华泰金工]]采用了两层集成策略：

### 第一层：随机种子集成

每个模型用不同随机数种子训练三次，三次结果等权集成，减轻随机性干扰。

### 第二层：模型架构集成

将Transformer、iTransformer、Crossformer三类模型的预测结果等权集成：
- 不同架构捕捉不同方面的信息
- 三类模型训练出的因子具有较高相关性，说明信号稳健
- 集成后周度RankIC从单模型最优约11.18%提升至11.64%

## 性能对比

| 方法 | 周度RankIC | 全A多头年化超额 |
|------|-----------|---------------|
| 仅GPT因子+Transformer | 11.18% | 25.51% |
| GPT因子+三模型集成 | 11.64% | 25.94% |

模型集成在中证1000增强测试中同样表现最优，年化超额收益20.25%~21.31%，信息比率3.18~3.60。
