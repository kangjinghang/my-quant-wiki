---
type: source
title: "从知识库到知识图谱：DeepSeek & GraphRAG"
created: 2025-02-26
updated: 2025-02-26
tags: [知识图谱, 大语言模型, GraphRAG, DeepSeek, 金融工程, 检索增强生成]
related: [guang-fa-jin-gong, graphrag, deepseek-r1, zhi-shi-tu-pu, jian-suo-zeng-qiang-sheng-cheng, ollama]
sources: ["[202502261306]广发金工从知识库到知识图谱DeepSeekGraphRAG.md"]
authors: [安宁宁, 陈原文, 王小康]
year: 2025
url: ""
venue: 广发证券金融工程研究报告
---
# 从知识库到知识图谱：DeepSeek & GraphRAG

## 摘要

广发金工团队于2025年发布的研究报告，系统探索了将[[deepseek-r1|DeepSeek-R1]]大模型与微软开源的[[graphrag|GraphRAG]]框架相结合，从非结构化金融研报中构建[[zhi-shi-tu-pu|知识图谱]]的完整方案。报告认为二级市场投研是GraphRAG的绝佳应用场景。

## 核心内容

### DeepSeek部署与硬件需求

报告详细介绍了使用[[ollama|Ollama]]框架在本地部署DeepSeek模型的流程，并给出了显存估算公式：

$$M = \left(\frac{P \times 4B}{32/Q}\right) \times 1.2$$

其中M为所需显存（GB），P为模型参数量，Q为参数精度位数，1.2为额外开销膨胀系数。

### GraphRAG技术架构

报告对比了传统[[jian-suo-zeng-qiang-sheng-cheng|RAG]]与GraphRAG的差异，指出传统RAG的核心缺陷：
1. 难以从全局视角串联不同信息
2. 仅基于文本块相似度检索，无法捕捉实体间复杂关系

GraphRAG通过知识图谱构建和[[she-qu-jian-ce-yu-leiden-suan-fa|社区检测]]解决了这些问题。

### 金融研报实测

报告使用三篇不同行业研报进行测试：
1. **传媒游戏行业**：准确提取Take Two并购链条，无重复无遗漏识别BMG Interactive为GTA开发者
2. **计算机行业（中望软件）**：完整梳理国产CAD领域投资逻辑，按技术创新、战略收购、市场拓展分类
3. **AIDC电源行业**：准确提取燃气轮机产业链上市公司布局及增长空间

## 局限性

- 评估主要依赖人工对比原文的主观评价，缺乏定量指标（准确率、召回率、延迟等）
- 微软原生GraphRAG提示词为英文，处理中文金融研报需额外修改提示词工程
- 本地14B模型在复杂推理任务上与满血版存在明显差距
- 研报本身的信息滞后或误导可能传导至GraphRAG生成的答案中

## 风险提示

- 大语言模型基于上下文预测回答，不能保证准确性
- 框架回答质量取决于输入文本语料质量
- 市场变化可能导致过往逻辑链条失效