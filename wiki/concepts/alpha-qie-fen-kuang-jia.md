---
type: concept
title: Alpha切分框架
created: 2021-06-02
updated: 2021-06-02
tags: [方法论, Alpha, 因子分解, 量化投资]
related: [heng-jie-mian-hui-gui-bo-li-fa, can-cha-zi-jin-liu-qiang-du-yin-zi, can-cha-fan-zhuan-yin-zi, yin-zi-qie-ge-lun]
sources: ["[202106021611]大单与小单资金流的alpha能力开源金工.md"]
---
# Alpha切分框架

## 定义

Alpha切分框架是开源金工团队提出的因子分析框架，将因子的整体alpha分解为**正向alpha**（来源于因子本身的预见性）和**负向alpha**（来源于对其他因子的暴露）两部分。

## 核心思想

以大单资金流强度因子为例：

```
整体alpha = 正向alpha（大单预见性）+ 负向alpha（反转因子暴露）
```

- **正向alpha**：大单行为本身的预见性直接带来的alpha，是因子真正的信息贡献
- **负向alpha**：大单净流入往往伴随股价上涨，因此因子多头组合隐含了对反转因子的负暴露，带来负向alpha

## 与横截面回归的关系

[[heng-jie-mian-hui-gui-bo-li-fa|横截面回归剥离]]操作本质上是Alpha切分框架的实证实现：
- 回归 = 从整体alpha中剔除负向alpha
- 残差 = 纯化后的正向alpha

通过这一操作，[[can-cha-zi-jin-liu-qiang-du-yin-zi|残差资金流强度因子]]实现了对原始资金流强度因子的显著提升。

## 框架的普适性

Alpha切分框架不仅适用于资金流因子，任何存在因子共线性（如价值因子与低波动因子的重叠、动量因子与盈利因子的交叉）的场景，都可以通过该框架理解alpha的真实来源，并据此进行因子纯化。

## 与因子切割论的关系

Alpha切分框架与[[yin-zi-qie-ge-lun|因子切割论]]共同构成开源金工的方法论体系：
- 因子切割论侧重于**发现**因子内部的异质结构
- Alpha切分框架侧重于**分解**因子alpha的来源构成
- 前者以分组为工具，后者以回归为工具