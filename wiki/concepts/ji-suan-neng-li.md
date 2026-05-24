---
type: concept
title: 计算能力（GPU）
created: 2024-04-16
updated: 2024-04-16
tags: [GPU, NVIDIA, 硬件指标]
related: [nvidia, cuda, gpu-bing-xing-ji-suan, fei-mi-jia-gou]
sources: ["[202404161705]专题报告并行计算在金融上的应用.md"]
---
# 计算能力（GPU）

**计算能力**（Compute Capability）是[[nvidia|NVIDIA]]定义的GPU硬件特性版本号，用于标识不同GPU产品在计算方面支持的功能和指令集。计算能力以"X.Y"格式表示，其中X为主要修订号，Y为次要修订号。

## 版本与架构对应

| 主要修订号 | 架构 | 代表产品 |
|-----------|------|---------|
| 9 | Hopper | H100 |
| 8 | Ampere | A100, RTX 3090 |
| 7 | Volta/Turing | V100, RTX 2080 |
| 6 | Pascal | P100 |
| 5 | Maxwell | GTX 980 |
| 3 | Kepler | K80 |
| 2 | Fermi | — |

## 核心含义

- **主要修订号相同** = 相同核心架构，支持相同的硬件特性
- **次要修订号** = 同一架构内的增量改进
- 计算能力决定了GPU的SM设计差异，直接影响可执行的计算任务类型

## 实际影响

现代深度学习框架和并行计算库对计算能力有最低要求：
- TensorFlow 2.0要求计算能力 ≥ 3.5
- [[rapids-cudf|RAPIDS/cuDF]]要求计算能力 ≥ 7.0

用户可通过`nvidia-smi`命令或运行CUDA Toolkit中的`deviceQuery`工具查看GPU的计算能力。