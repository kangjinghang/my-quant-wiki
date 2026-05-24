---
type: entity
title: NVIDIA（英伟达）
created: 2024-04-16
updated: 2024-04-16
tags: [GPU, 硬件, 并行计算, 深度学习]
related: [cuda, gpu-bing-xing-ji-suan, fei-mi-jia-gou, ji-suan-neng-li, rapids-cudf]
sources: ["[202404161705]专题报告并行计算在金融上的应用.md"]
---
# NVIDIA（英伟达）

**NVIDIA**（英伟达）是全球领先的GPU（图形处理器）硬件及[[cuda|CUDA]]并行计算生态提供商，其产品广泛应用于图形处理、深度学习、科学计算和金融量化等领域。

## GPU架构演进

| 架构 | 年代 | 主要修订号（计算能力） | 备注 |
|------|------|----------------------|------|
| [[fei-mi-jia-gou|费米（Fermi）]] | 2010 | 2.x | 第一个完整GPU架构 |
| 开普勒（Kepler） | 2012 | 3.x | — |
| 麦克斯韦（Maxwell） | 2014 | 5.x | — |
| Pascal | 2016 | 6.x | 开始向深度学习发展 |
| Volta | 2017 | 7.x | — |
| Turing | 2018 | 7.5 | — |
| Ampere | 2020 | 8.x | — |
| Hopper | 2022 | 9.x | 最新架构 |

## 关键里程碑

- **2001年**：GeForce3发布，实现DirectX 8.0标准，首次允许开发者对GPU计算实现精度控制
- **2006年**：GeForce 8800 GTX发布，第一块基于CUDA架构的GPU，标志着GPU通用计算时代开启
- **2010年**：费米架构发布，首个完整GPU计算架构，包含512个CUDA核心

## [[ji-suan-neng-li|计算能力]]体系

NVIDIA定义了"计算能力"（Compute Capability）版本号来标识GPU硬件支持的特性。主要修订号相同意味着相同核心架构。现代深度学习框架对计算能力有最低要求（如TensorFlow 2.0要求≥3.5）。

## 产品线

- **GeForce系列**：面向消费级市场（如RTX 4090），核心数量优势明显
- **专业计算卡**（如L4、A100）：面向深度学习和并行计算，功耗优化更佳
- **RTX系列**：支持RAPIDS的最低门槛为RTX 2060或T500以上

华创金工建议：个人研究可选GeForce高端卡，专业深度学习或并行计算研究建议配置专业卡。