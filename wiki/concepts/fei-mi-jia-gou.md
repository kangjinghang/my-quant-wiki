---
type: concept
title: 费米架构
created: 2024-04-16
updated: 2024-04-16
tags: [GPU, NVIDIA, 计算机体系结构]
related: [nvidia, cuda, gpu-bing-xing-ji-suan, ji-suan-neng-li]
sources: ["[202404161705]专题报告并行计算在金融上的应用.md"]
---
# 费米架构

**费米架构**（Fermi Architecture）是[[nvidia|NVIDIA]]于2010年发布的第一个完整GPU计算架构，计算能力版本号为2.x。它是理解GPU并行计算核心逻辑的经典教学案例。

## 架构组成

费米计算核心由16个SM（流多处理器，Stream Multiprocessor）组成：

- **每个SM包含**：
  - 2个线程束（Warp）
  - 16组加载存储单元（LD/ST）
  - 4个特殊函数单元（SFU）
- **每个线程束包含**：16个CUDA Core
- **每个CUDA Core包含**：1个浮点数单元（FPU）+ 1个逻辑运算单元（ALU）
- **总计**：16 SM × 2 Warp × 16 Core = **512个CUDA核心**

## 工作原理

SM可拆分为一组流处理器（Stream Processors），每个流处理器包含一个可执行线程的核心（Core）。所有核心可在同一时刻在不同数据上执行同一程序，这是GPU加速计算的关键原理。每个SM还包含一定量寄存器，用于存放GPU上的局部变量。

## 内存配置

- 最多6GB GDDR5 DRAM显存
- CUDA核心只能通过GPU内存获取数据
- 高速缓存减少对全局内存的访问次数
- 数据需在Host（CPU）内存与Device（GPU）内存之间传输

## 历史意义

费米架构是GPU从图形渲染专用硬件向通用计算平台转型的标志性产物，奠定了后续Kepler、Maxwell、Pascal、Volta、Ampere、Hopper等架构的基础设计理念。