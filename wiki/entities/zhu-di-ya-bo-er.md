---
type: entity
title: 朱迪亚·珀尔
created: 2021-01-06
updated: 2021-01-06
tags: [人物, AI科学家, 因果推断, 图灵奖]
related: [do-suan-zi-yu-yin-guo-tui-duan, xiang-guan-xing-yu-yin-guo-xing, liang-hua-yu-zhu-guan-fen-xi-de-dui-li-tong-yi]
sources: ["[202101060800]量化与主观思考的对立与统一.md"]
---
# 朱迪亚·珀尔

## 简介

朱迪亚·珀尔（Judea Pearl），著名人工智能科学家，图灵奖得主，因果关系理论的奠基人。他提出的[[do-suan-zi-yu-yin-guo-tui-duan|do算子]]和因果图算法为区分统计相关性与真正因果关系提供了严格的数学框架。

## 核心贡献

- **do算子**：提出用P(Y|do(X))替代P(Y|X)来定义因果关系，通过"干预"而非"观察"的概念从根本上区分因果与相关。
- **因果图算法**：基于有向无环图（DAG）构建变量间的因果关系结构，实现因果关系的自动化判定。
- **因果推断理论体系**：将因果性从概率论的框架中独立出来，建立了一套完整的因果推断数学语言。

## 代表著作

- 《为什么：关于因果关系的新科学》（*The Book of Why: The New Science of Cause and Effect*）

## 在量化投资中的引用

[[zhong-yin-liang-hua-tuan-dui|中银量化团队]]在[[liang-hua-yu-zhu-guan-fen-xi-de-dui-li-tong-yi|量化与主观思考的对立与统一]]中引用珀尔的理论，指出当前量化投资中大量因子模型只能回答P(Y|X)>P(Y)（统计相关性），无法回答P(Y|do(X))>P(Y)（因果关系），这是量化模型失效的深层根源之一。建议采用因果图算法作为量化建模的改进方向。