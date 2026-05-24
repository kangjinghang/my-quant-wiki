---
type: entity
title: Brinson归因模型
created: 2021-02-18
updated: 2021-02-18
tags: [归因分析, 基金研究, 行业配置]
related: [hang-ye-zhu-dong-quan-zhong, hu-shen-300-zhi-shu-zeng-qiang-ji-jin, zhi-shu-zeng-qiang-ce-lue]
sources: ["[202102180801]开源量化评论行业量化配置在沪深300增强上的应用.md"]
---
# Brinson归因模型

## 概述

Brinson归因模型是一种经典的基金业绩归因分析框架，用于将组合的超额收益拆解为不同来源的贡献。在本维基语境中，该模型被[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]用于拆解[[hu-shen-300-zhi-shu-zeng-qiang-ji-jin|沪深300指数增强基金]]的行业配置收益。

## 核心原理

Brinson模型将超额收益分解为以下几项：

- **配置效应（Allocation Effect）**：因行业权重偏离基准而产生的收益贡献
- **选择效应（Selection Effect）**：在给定行业权重下，因个股选择产生的收益贡献
- **交互效应（Interaction Effect）**：配置与选择的联合效应

## 在本报告中的应用

开源金工通过Brinson归因分解，提取沪深300指数增强基金的**行业配置收益**，发现：

1. 行业配置收益与基金超额收益呈**明显正相关**
2. 近年来行业配置分化度越来越大
3. 2020年行业配置收益最高达29.8%，但也有部分基金为负值

这一发现为"行业量化配置能够显著增厚指数增强收益"提供了实证支撑。

## 关联概念

- [[hang-ye-zhu-dong-quan-zhong|行业主动权重]]：Brinson归因中"配置效应"的量化实现手段
- [[zhi-shu-zeng-qiang-ce-lue|指数增强策略]]：Brinson归因的应用场景
- [[xing-ye-lun-dong|行业轮动]]：行业配置收益的信号来源
