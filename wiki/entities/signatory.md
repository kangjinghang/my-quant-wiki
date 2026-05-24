---
type: entity
title: Signatory
created: 2023-11-30
updated: 2023-11-30
tags: [工具, Python库, 机器学习]
related: [log-signature-dui-shu-qian-ming, logsig-alpha-yin-zi-sheng-cheng-mo-xing]
sources: ["[202311302200]日内成交量分布因子及LogsigAlpha因子生成因子选股系列之六.md"]
---
# Signatory

## 概述

用于计算路径Signature和Log-signature的Python库，由Kidger和Lyons开发，在ICLR 2021上发表。支持CPU和GPU上的可微分计算，可与深度学习框架无缝集成。

## 核心功能

- 计算路径的Signature变换
- 计算路径的Log-signature变换
- 支持高阶截断
- 提供自动微分功能，可直接用于神经网络训练

## 在量化投资中的应用

在[[dong-bei-zheng-quan-jin-gong-tuan-dui|东北金工]]的[[logsig-alpha-yin-zi-sheng-cheng-mo-xing|Logsig-Alpha因子生成模型]]中，Signatory被用于计算日内成交量序列的Log-signature特征集（10阶截断），是模型第一模块的核心计算工具。

## 参考文献

Kidger, P. & Lyons, T. "Signatory: differentiable computations of the signature and logsignature transforms, on both CPU and GPU." International Conference on Learning Representations (2021).