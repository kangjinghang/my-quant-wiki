---
type: entity
title: CUDA
created: 2024-04-16
updated: 2024-04-16
tags: [GPU, 并行计算, NVIDIA, 编程框架]
related: [gpu-bing-xing-ji-suan, nvidia, numba, rapids-cudf, bing-xing-ji-suan]
sources: ["[202404161705]专题报告并行计算在金融上的应用.md"]
---
# CUDA

**CUDA**（Compute Unified Device Architecture，统一计算设备架构）是[[nvidia|NVIDIA]]公司推出的GPU并行计算编程模型和软件平台。CUDA允许开发人员使用C编程语言编写并行程序，在NVIDIA GPU上执行通用计算任务，而不仅限于传统图形渲染。

## 核心概念

### 层次编程模型

CUDA采用"层次"编程思想，将程序分为两部分：
- **Host（主机/CPU）**：负责任务分发和流程控制
- **Device（设备/GPU）**：负责执行并行计算任务

### 线程组织结构

CUDA通过两级层次定义线程：
- **Grid（线程格）**：最高层级，包含多个Block
- **Block（线程块）**：中间层级，包含多个Thread
- **Thread（线程）**：最小执行单元

线程编号支持一维、二维、三维索引，通过`(x + y·Dx + z·Dx·Dy)`等公式进行复杂寻址。

### SM（流多处理器）

SM是GPU计算的核心调度单元。以[[fei-mi-jia-gou|费米架构]]为例，每个SM包含CUDA Core组、加载存储单元（LD/ST）和特殊函数单元（SFU）。所有核心可在同一时刻对不同数据执行同一程序，这是GPU加速计算的关键。

## 计算库生态

NVIDIA提供了一系列高性能CUDA计算库：
- **cuDNN**：深度神经网络加速库
- **cuBLAS**：基础线性代数子程序库
- **cuSPARSE**：稀疏矩阵运算库

华创金工报告建议：开发者自编的核函数很难在性能上超过NVIDIA官方计算库，推荐优先使用成熟库。

## 数据传输开销

使用CUDA时，数据需在Host内存和Device内存之间复制。这一传输开销意味着**数据量较少时GPU计算反而更慢**，是决定GPU加速适用性的关键因素。

## 在量化金融中的应用

CUDA是[[rapids-cudf|RAPIDS/cuDF]]、[[numba|Numba]] GPU加速等上层Python工具的底层支撑，也是TensorFlow、PyTorch等深度学习框架的GPU计算基础。