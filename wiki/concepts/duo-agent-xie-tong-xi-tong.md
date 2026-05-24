---
type: concept
title: 多Agent协同系统
created: 2025-05-14
updated: 2025-05-14
tags: [AI智能体, 多Agent, 协同系统, 固收研究]
related: [ti-shi-ci-gong-cheng-prompt-engineering, jian-suo-zeng-qiang-sheng-cheng-rag, hua-tai-gu-shou, manus]
sources: ["[202505140721]华泰固收债市研究智能体Prompt与多Agent协同固收量化系列报告.md"]
---
# 多Agent协同系统

## 定义

多Agent协同系统是指设计多个大语言模型智能体串联或并联工作，模拟人类团队协作模式，各智能体承担不同角色、分工完成复杂研究任务的系统架构。类似于[[manus|Manus]]等行业标杆产品的思路。

## 设计原理

主观研究是一项多环节、多任务、多限定的工程，往往需要不断"反刍"（反复修改材料或验证观点）。单个Prompt或单个大模型智能体难以单独完成，因此需要创造多Agent协作的工作流。

## 三大核心模块

1. **任务分配机制**：让每个Agent分别读取对应的Prompt，处理不同任务。通过差异化Prompt明确各Agent职责
2. **信息共享通道**：确保各Agent之间数据与结果的实时交互，各Agent可根据需要相互提供数据和结果
3. **反馈优化回路**：通过循环迭代持续优化输出质量，循环反馈推动各Agent反复优化自己的输出

## 12-Agent系统设计（华泰固收方案）

### 核心研究Agent
- **Agent1_Director（总控）**：统筹全局，拆分任务并分发给各研究Agent，收集拼接初稿
- **Agent2_Researcher**：事件描述（100字限定），参考历史和样例
- **Agent3_Researcher**：来龙去脉分析（500字限定），需特定Prompt
- **Agent4_Researcher**：市场影响分析（500字限定），需多轮语言风格及逻辑核验
- **Agent5_Researcher**：思辨性模块，提出启示，建议用RAG强化
- **Agent6_Researcher**：操作建议（300字限定），语言风格重要

### 质量控制子系统
- **Agent7_LogicChecker（逻辑校验）**：使用金字塔原理、三段论、图尔敏法则进行逻辑核验
- **Agent8_StyleModifier（风格润色）**：总结样例语言风格→比对差异→修改
- **Agent9_QualityController（质量控制）**：对生成内容打分或评级，直到满足目标要求（如85分以上）
- **Agent10_WordsPilot（要点引导）**：用户手动输入要点，引导大模型严格遵守并扩展
- **Agent11_ReferenceProvider（资料提供）**：解析PDF、新闻来源、图片等信息
- **Agent12_OnlineSearcher（增强搜索）**：根据参考源扩大信息池

## 执行流程

1. **第一轮**：Director拆分任务→Researcher独立写作（同时进行逻辑查验和风格润色）→Director收集拼接→逻辑修改→风格修改→质量打分
2. **第二轮（若未通过）**：将评价返回Director→生成修改大纲→再次分派→重复流程→再次打分
3. **通过后**：生成报告交付用户

## 关键Prompt模板

系统提供了三个核心Prompt模板：
1. **逻辑校验Prompt**：输出逻辑评分（1-10分）、关键漏洞、增强建议、验证结论
2. **风格润色Prompt**：基于正式专业风格、客观中立态度、简洁清晰表达等五维风格指南
3. **规范行文Prompt**：遵循金字塔原理、禁止输出思考过程、采用"提问-解释"结构

## 与RAG的集成

系统可设计专门的"检索Agent"与[[jian-suo-zeng-qiang-sheng-cheng-rag|RAG知识库]]交互，或为每个Agent嵌入RAG使其在任务中自动检索权威资料。[[agentic-rag|Agentic RAG]]范式将自主Agent与检索增强融合，被认为是构建动态决策智能系统的关键。

## 局限性

- 系统输出质量缺乏量化评估（如准确率对比、人工评分统计）
- 多Agent协作传导不畅可能导致指令传达错误或执行延迟
- 实现复杂度和计算资源消耗较高