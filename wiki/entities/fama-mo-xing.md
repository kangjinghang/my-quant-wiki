---
type: entity
title: FAMA模型
created: 2025-12-16
updated: 2025-12-16
tags: [LLM, 因子挖掘, 智能体, 量化模型]
related: [llm-yin-zi-wa-ju, llm-liang-hua-jiao-yi, quant-4-0]
sources: ["[202512161622]2025年LLM量化交易全解析技术架构与实战案例.md"]
---
# FAMA模型

FAMA（FActor Mining Agent）是一个基于大语言模型的因子挖掘智能体，代表了[[llm-yin-zi-wa-ju|LLM因子挖掘]]领域的最新突破。该模型发表于ACL Findings 2024（Zhang et al., 2024）。

## 核心架构

FAMA基于蒙特卡洛树搜索（MCTS）驱动的LLM因子挖掘框架，通过LLM的指令跟随和推理能力，在MCTS驱动的探索空间中迭代生成和优化符号alpha公式。关键创新在于利用金融回测的定量反馈指导MCTS探索，实现对广阔搜索空间的高效导航。

## 两大核心机制

### CSS机制（Cross-Sample Selection）
通过整合低相关性的多样化因子作为上下文样本，有效减轻了LLM挖掘因子的同质化问题。CSS确保每次因子生成时，LLM能够参考差异化而非重复性的历史样本。

### CoE机制（Chain-of-Experience）
通过融入成功挖掘经验的路径作为经验提示，促进上下文学习对新模式的探索。CoE机制使LLM能够在已有成功经验的基础上拓展搜索方向，避免在已知区域过度探索。

## 性能表现

- RankIC达0.054，相比传统Alpha101的0.018提升200%
- RankICIR达0.485，远超传统方法的0.200
- 仅使用10%的训练数据即可超越使用100%数据的传统方法

## 局限性

上述性能数据来自学术论文引用，缺少独立复现验证。LLM生成因子的经济学可解释性仍需进一步研究。