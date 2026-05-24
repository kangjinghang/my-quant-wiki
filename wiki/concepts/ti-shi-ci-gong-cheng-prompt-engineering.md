---
type: concept
title: 提示词工程（Prompt Engineering）
created: 2025-05-14
updated: 2025-05-14
tags: [大模型, 提示词, AI方法论, 量化研究]
related: [si-wei-lian-chain-of-thought, shang-xia-wen-xue-xi-in-context-learning, rappe-li-kuang-jia, duo-agent-xie-tong-xi-tong, hua-tai-gu-shou]
sources: ["[202505140721]华泰固收债市研究智能体Prompt与多Agent协同固收量化系列报告.md"]
---
# 提示词工程（Prompt Engineering）

## 定义

提示词工程是通过设计高质量上下文（Prompt）引导大语言模型生成优质内容的方法论。其本质是"经过逻辑思考后给出更有'含金量'的上下文而非简单的问答"，让AI"听懂"并"执行"复杂任务，同时控制输出的质量与方向。

## 底层机制

Prompt对大语言模型引导的三个底层机制：

1. **激活相关参数**：Prompt中的关键词和上下文信息能够激活模型中与之相关的参数，引导模型更倾向于使用这些参数生成符合用户需求的输出
2. **调整概率分布**：精心设计的Prompt提供丰富上下文信息，使模型得到更合理的输出概率表，更准确地预测下一个词
3. **减少歧义和不可靠输出**：通过明确的指示和上下文信息，减少任务描述中的歧义，避免生成不符合预期的结果

## 核心要素

一个完整的Prompt通常包含四个核心要素：

1. **指示（Instructions）**：明确的任务描述，告诉模型需要执行的具体操作
2. **上下文（Context）**：与任务相关的背景信息，帮助模型理解任务所处的环境或情境
3. **示例（Examples）**：通过给出具体示例展示任务执行方式或所需输出格式
4. **输出（Output）**：描述期望的输出格式，以便后续模块能够自动解析结果

## 理论支撑

提示词设计的理论基础包括[[shang-xia-wen-xue-xi-in-context-learning|上下文学习]]（Zero-shot与Few-shot Learning）和[[si-wei-lian-chain-of-thought|思维链]]（Chain-of-Thought）机制。上下文学习允许模型通过上下文信息理解任务；思维链要求模型在输出最终答案前展示推理步骤，提升复杂推理任务表现。

## 固收研究专用设计

[[hua-tai-gu-shou|华泰固收]]提出固收研究Prompt设计的6条细节：

1. 角色主要以"债券基金经理"、"权益研究员"、"资产配置研究员"等为主
2. 目标可归为解读新闻、概念阐述和信息总结，语言风格以"科普文"或"商业研究报告"为主
3. 强调可解释性和归因，需提示大模型依据"三段论"、"图尔敏法则"等逻辑框架
4. 主观明确历史比较的时点（如"参考2015年A股牛市经验"）
5. 示例或输出格式应提前详细写好（如"债券分析的五方面……"）
6. 加入反馈与限定（如"请保证结论100%有依据"）

## 设计框架

实践中涌现出多种Prompt设计框架，典型代表包括：
- [[rappe-li-kuang-jia|RAPPEL框架]]：六部分设计法（Role-Action-Prime-Prompt-Evaluate-Learn）
- BROKE框架、CHAT框架、CRISPE框架、CARE框架等

## 实验验证

[[kimi-1-5|Kimi-1.5]]三组递进式Prompt实验验证了提示词的价值：从简单概括→增加启示→诙谐风格，同一问题的输出质量显著不同，展示了"知识涌现"现象。

## 局限性

- "说的够细"本身很难，往往需要将问题分解为数十个小点
- 单纯Prompt难以解决[[da-mo-xing-huan-jue|大模型幻觉]]问题，需配合[[jian-suo-zeng-qiang-sheng-cheng-rag|RAG]]与[[su-ge-la-di-ti-shi-yu-zi-wo-jian-cha|反幻觉机制]]
- 对于复杂研究任务，单个Prompt通常难以胜任，需升级为[[duo-agent-xie-tong-xi-tong|多Agent协同系统]]