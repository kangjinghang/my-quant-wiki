---
type: concept
title: 本地化大模型部署
created: 2025-02-26
updated: 2025-02-26
tags: [大语言模型, 本地部署, GPU, 显存]
related: [deepseek-r1, ollama]
sources: ["[202502261306]广发金工从知识库到知识图谱DeepSeekGraphRAG.md"]
---
# 本地化大模型部署

在本地硬件（利用GPU显存）运行开源大语言模型的实践方案，使研究团队无需依赖云端API即可使用大模型进行推理和信息抽取。

## 显存估算公式

$$M = \left(\frac{P \times 4B}{32/Q}\right) \times 1.2$$

- **M**：所需显存（GB）
- **P**：模型参数量
- **4B**：4 bytes/parameter（FP32或FP16基础）
- **Q**：模型参数精度（FP16为16-bit，INT8为8-bit）
- **1.2**：额外开销膨胀系数

## 示例计算

7B参数模型在FP16精度下：$M = (7B \times 4 / (32/16)) \times 1.2 = 14B \times 1.2 = 16.8GB$

## 部署方式

1. **HuggingFace + Transformers**：直接下载模型文件，通过代码调用，灵活但门槛高
2. **Ollama**：命令行快速部署，适合有技术基础的用户（推荐）
3. **LM Studio**：提供UI界面，功能更广泛但不开源

## 能力与成本权衡

广发金工测试表明，本地14B参数模型具备基本推理能力，但在复杂逻辑推理任务上与满血版（671B）存在明显差距。实际生产级应用（如全市场研报解析）仍需依赖大算力环境。